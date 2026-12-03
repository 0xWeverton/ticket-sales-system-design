Pra esse cenário, eu entendo que temos três principais problemas p/ resolver: a quantidade de acessos simultâneos, a consistência do estoque de ingressos e a garantia de uma ordem justa de atendimento

Minha proposta seria trabalhar com uma fila virtual de espera antes mesmo de permitir que o usuário acesse o fluxo de compra. Dessa forma, conseguimos controlar quantas pessoas entram simultaneamente no sistema, respeitando a ordem de chegada registrada no servidor, sem depender da velocidade da internet do usuário durante o checkout

Uma CDN p/ distribuição de conteúdo estático, um WAF para proteção contra acessos abusivos e um load balancer para distribuir as requisições entre diferentes instâncias da aplicação, permitindo escalar horizontalmente conforme a demanda

No backend, trabalharia com Node.js, Fastify, Redis e PostgreSQL. O Redis seria responsável pelo gerenciamento da fila virtual, enquanto o PostgreSQL seria a fonte de verdade para o estoque de ingressos

Ao iniciar uma compra, o ingresso seria reservado temporariamente por meio de uma operação atômica no banco de dados, caso o pagamento não seja concluído dentro do prazo estabelecido, o ingresso voltaria a ficar disponível. Isso evita que duas pessoas consigam comprar o mesmo ingresso, mesmo que estejam realizando a operação simultaneamente

Também utilizaria mensageria para desacoplar processos como emissão dos ingressos e envio de notificações, além de garantir a idempotência no processamento dos pagamentos e webhooks

Por fim, implementaria monitoramento da aplicação, métricas de utilização das filas, latência das requisições e disponibilidade dos serviços

![Diagrama da arquitetura de venda de ingressos](arquitetura-ingressos.png)
