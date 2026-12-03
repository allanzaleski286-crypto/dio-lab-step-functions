
flowchart TD
 A([Início]) --> B[Receber pedido]
 B --> C[Validar dados com Lambda]
 C --> D{Valor acima de R$ 1.000?}
 D -->|Não| F[Processar pedido]
 D -->|Sim| E[Solicitar análise]
 E --> G{Aprovado?}
 G -->|Sim| F
 G -->|Não| H([Pedido recusado])
 F --> I{Processamento funcionou?}
 I -->|Sim| J([Pedido concluído])
 I -->|Não| K[Retry e Catch]
 K --> L([Tratar erro])


---Projeto Integrador — Automação de Pedidos com AWS Step Functions

 1. Introdução

Este projeto apresenta uma proposta de automação de processamento de pedidos utilizando o AWS Step Functions e outros serviços da AWS.

O objetivo é demonstrar como diferentes etapas podem ser organizadas em um workflow automatizado.

2. Objetivo do projeto

Desenvolver uma estrutura conceitual para automatizar o processamento de pedidos de uma loja virtual.

O fluxo deverá receber informações, validar dados, verificar condições e encaminhar o pedido para processamento.

3. Serviços envolvidos

 AWS Step Functions

Responsável por organizar e controlar as etapas do workflow.

AWS Lambda

Responsável por executar funções específicas, como validar os dados recebidos e processar pedidos.

 Amazon CloudWatch

Pode ser utilizado para monitorar logs e acompanhar o funcionamento da aplicação.

4. Etapas do workflow

1. **Recebimento:** o processo recebe os dados do pedido.
2. **Validação:** uma função Lambda verifica as informações.
3. **Decisão:** o Step Functions verifica o valor do pedido.
4. **Análise:** pedidos acima de R$ 1.000 seguem para uma etapa de análise.
5. **Processamento:** pedidos liberados seguem para processamento.
6. **Tratamento de erros:** Retry e Catch podem ser utilizados para lidar com falhas.
7. **Finalização:** o processo termina com sucesso ou com tratamento de erro.

5. Recursos utilizados

- Workflows.
- Máquinas de estado.
- Estados Task e Choice.
- Integração com AWS Lambda.
- Tratamento de erros com Retry e Catch.
- Monitoramento com Amazon CloudWatch.

 6. Benefícios da solução

- Automatização do processamento de pedidos.
- Organização das etapas.
- Redução de tarefas manuais.
- Melhor controle das execuções.
- Facilidade no tratamento de falhas.

7. Conclusão

O projeto demonstra como o AWS Step Functions pode ser utilizado para organizar processos automatizados e integrar diferentes serviços da AWS.

A atividade contribuiu para compreender conceitos importantes de computação em nuvem, automação e arquitetura de aplicações Serverless.

 8. Observação

Este projeto é uma documentação conceitual desenvolvida para fins de estudo. Não representa uma aplicação implantada ou executada em ambiente AWS.

Referências

- [AWS Step Functions](https://docs.aws.amazon.com/step-functions/)
- [AWS Lambda](https://docs.aws.amazon.com/lambda/)
- [Amazon CloudWatch](https://docs.aws.amazon.com/cloudwatch/)
