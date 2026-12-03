# Venda de ingressos em alta concorrência

Proposta de arquitetura para a abertura de vendas de um megashow com estoque
limitado e milhares de compradores simultâneos. O desenho considera ingressos
sem assento marcado e uma unidade por admissão.

![Diagrama da venda de ingressos. A fila virtual libera o checkout somente após a reserva no PostgreSQL. O pagamento confirmado gera a emissão assíncrona do ingresso.](architecture.svg)

## Fila e admissão

A CDN serve a página de espera. O WAF aplica limites de requisições e controles
contra bots. A fila no Redis registra uma posição por conta e evento. Na abertura,
o sistema sorteia a ordem de quem já está na sala de espera. As novas entradas
seguem a ordem em que chegam ao servidor (FIFO). Atualizações da página e
reconexões recuperam a mesma posição.

O controlador reserva estoque para o próximo da fila **antes** de emitir o token
de checkout. Assim, quem entra depois não pode tomar um ingresso reservado
enquanto o cliente anterior conclui o pagamento. O token vincula a reserva à
conta e tem prazo definido pelo servidor. O controlador avança a fila após o
commit e reutiliza a reserva se precisar repetir a operação. Durante falhas que
comprometam a ordem da fila, o sistema pausa novas admissões.

## Estoque e pagamento

O PostgreSQL é a fonte de verdade. A API de checkout roda em instâncias Node.js
com Fastify atrás de um balanceador. O controlador usa a seguinte atualização
para tentar reservar uma unidade.

```sql
UPDATE ticket_inventory
SET available = available - 1
WHERE event_id = $1
  AND available > 0
RETURNING available;
```

A criação da reserva com prazo e identificador único de admissão ocorre na
mesma transação. Se o `UPDATE` não retornar uma linha, não há vaga para abrir
outro checkout. Quando todas as unidades restantes estão reservadas, a fila
aguarda a liberação de estoque. A venda encerra quando todas estão confirmadas.

Cada cobrança usa uma chave de idempotência vinculada ao pedido. A API valida a
assinatura e deduplica os webhooks do gateway. A expiração e a confirmação
disputam a mesma reserva no banco. Só uma transição pode vencer. A expiração
devolve a unidade ao estoque uma única vez. Se a aprovação chegar depois do
prazo ou após a liberação da reserva, o sistema concilia o pagamento e inicia
um estorno idempotente.

## Emissão e operação

Com o pagamento aprovado e a reserva vigente, a transação confirma o pedido,
registra o ingresso e grava o evento na outbox. Um processo publica o evento na
fila BullMQ. Os workers disponibilizam o ingresso e enviam a notificação de
forma idempotente. Falhas são reprocessadas com espera crescente. Ao esgotar as
tentativas, o job segue para uma fila de falhas (DLQ).

A fila absorve picos e libera compras de acordo com a capacidade do checkout e
do banco. A equipe monitora tempo de espera, taxa de admissão, latência da API e
do PostgreSQL, expiração de reservas e atraso na emissão para ajustar o limite.
