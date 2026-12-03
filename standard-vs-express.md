AWS Step Functions — Standard vs Express

 Introdução

O AWS Step Functions oferece dois tipos principais de workflows: Standard e Express.

Cada modalidade atende a diferentes necessidades de automação, dependendo da duração, volume e características do processo.

 1. Standard Workflows

Os Standard Workflows são indicados para processos que podem durar mais tempo e precisam de um histórico detalhado de execução.

 Características

- Duração máxima de até um ano.
- Histórico detalhado das execuções.
- Execução com garantia de processamento exatamente uma vez para cada etapa, conforme as regras do serviço.
- Indicados para processos empresariais mais complexos.

 Exemplos de uso

- Aprovação de pedidos.
- Processos financeiros.
- Gerenciamento de solicitações.

 2. Express Workflows

Os Express Workflows são indicados para processos rápidos e com grande volume de execuções.

 Características

- Duração máxima de até cinco minutos.
- Suportam grande quantidade de execuções.
- Podem operar nos modos assíncrono e síncrono.
- São indicados para automações rápidas.

 Exemplos de uso

- Processamento de eventos.
- Processamento de dados.
- Automação de tarefas rápidas.

 3. Comparação

| Característica | Standard | Express |
|---|---|---|
| Duração máxima | 1 ano | 5 minutos |
| Volume | Processos de menor frequência | Alto volume |
| Histórico | Detalhado | Conforme o modo |
| Cobrança | Transições de estado | Execuções e duração |

 4. Conclusão

A escolha entre Standard e Express depende das necessidades do projeto.

Standard é mais indicado para processos longos e que exigem histórico detalhado. Express é mais adequado para processos rápidos e com grande volume de execuções.

 Referência

[Documentação oficial AWS — Standard e Express Workflows](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html)
