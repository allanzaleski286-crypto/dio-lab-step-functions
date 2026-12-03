 Laboratório DIO — AWS Step Functions

Estudos e exemplos práticos sobre automação de workflows utilizando o AWS Step Functions.

 Sobre o projeto

Este repositório foi desenvolvido como parte de um desafio da plataforma DIO, com o objetivo de consolidar conhecimentos sobre o AWS Step Functions, suas funcionalidades e possibilidades de integração com outros serviços da Amazon Web Services (AWS).

O projeto apresenta conceitos, exemplos de máquinas de estado, tratamento de erros, monitoramento e um cenário integrador.

**Importante:** Este laboratório possui finalidade educacional. Os exemplos apresentados são documentações e modelos conceituais, não representando recursos implantados ou executados em uma conta AWS.

 O que é AWS Step Functions?

O AWS Step Functions é um serviço da AWS que permite criar, executar e monitorar fluxos de trabalho por meio de máquinas de estado.

Com ele, é possível organizar diferentes etapas de um processo, integrar serviços e automatizar tarefas de maneira estruturada.

 Objetivos de aprendizagem

- Compreender o funcionamento do AWS Step Functions.
- Conhecer o conceito de workflows e máquinas de estado.
- Entender os principais tipos de estados.
- Conhecer as integrações com AWS Lambda.
- Aprender conceitos de tratamento de erros com Retry e Catch.
- Entender o monitoramento de execuções.
- Documentar conhecimentos técnicos utilizando o GitHub.

Conteúdo do laboratório

| Arquivo | Descrição |
|---|---|
| [workflow-aprovacao.md](workflow-aprovacao.md) | Exemplo conceitual de workflow para aprovação de pedidos. |
| [maquina-estados.json](maquina-estados.json) | Exemplo de definição de máquina de estados. |
| [standard-vs-express.md](standard-vs-express.md) | Comparação entre workflows Standard e Express. |
| [integracao-step-functions-lambda.json](integracao-step-functions-lambda.json) | Exemplo de integração com AWS Lambda. |
| [integracao-lambda.md](integracao-lambda.md) | Explicação sobre a integração entre Step Functions e Lambda. |
| [tratamento-erros.md](tratamento-erros.md) | Conceitos de tratamento e recuperação de erros. |
| [exemplo-retry-catch.json](exemplo-retry-catch.json) | Exemplo de utilização de Retry e Catch. |
| [monitoramento-execucoes.md](monitoramento-execucoes.md) | Conceitos de monitoramento das execuções. |
| [projeto-integrador.md](projeto-integrador.md) | Cenário integrador de processamento de pedidos. |

 Principais conceitos

Workflows
Sequências de etapas organizadas para executar um processo.

 Máquinas de estado
Estruturas que definem as etapas de um fluxo de trabalho e as transições entre elas.

Tipos de estados
- **Task:** executa uma tarefa.
- **Choice:** permite tomar decisões.
- **Pass:** transmite dados sem executar uma tarefa.
- **Wait:** aguarda determinado período.
- **Succeed:** representa uma execução concluída com sucesso.
- **Fail:** representa uma execução encerrada com falha.

Tratamento de erros
- **Retry:** permite repetir uma etapa quando ocorre um erro.
- **Catch:** permite direcionar o fluxo para um tratamento específico após uma falha.

 Aplicações práticas

O AWS Step Functions pode ser utilizado em:
- Automação de tarefas.
- Processamento de dados.
- Integração entre serviços AWS.
- Orquestração de aplicações.
- Gerenciamento de processos com várias etapas.

 Aprendizados

Durante este laboratório, desenvolvi conhecimentos sobre a organização de workflows, funcionamento de máquinas de estado, integração com Lambda, tratamento de erros e monitoramento de execuções.

Também pratiquei a documentação técnica e a organização de projetos utilizando o GitHub.

 Referências

- [Documentação oficial do AWS Step Functions](https://docs.aws.amazon.com/step-functions/)
- [Documentação de máquinas de estado](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-statemachines.html)
- [Plataforma DIO](https://www.dio.me/)

---

Desenvolvido como parte de um desafio prático da DIO.
