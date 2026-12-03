# Integração AWS Step Functions com AWS Lambda

## Introdução

O AWS Step Functions permite integrar diferentes serviços da AWS para criar processos automatizados.

Uma das integrações mais utilizadas é com o AWS Lambda.

## O que é AWS Lambda?

AWS Lambda é um serviço de computação sem servidor (Serverless), que permite executar códigos sem precisar gerenciar servidores.

## Como funciona a integração?

1. O Step Functions inicia o workflow.
2. Uma etapa do tipo Task chama uma função Lambda.
3. A Lambda recebe os dados enviados pelo workflow.
4. A função executa o código programado.
5. O resultado retorna ao Step Functions.
6. O workflow pode continuar ou finalizar.

## Exemplo prático

Imagine um sistema de cadastro de clientes.

O Step Functions organiza o processo e chama uma função Lambda responsável por validar os dados recebidos.

Após a validação, o resultado retorna ao workflow.

## Benefícios da integração

- Automatização de processos.
- Reutilização de funções.
- Redução da necessidade de administrar servidores.
- Integração entre serviços AWS.
- Organização das etapas de execução.

## Aprendizado

A integração entre Step Functions e Lambda permite construir aplicações automatizadas, organizando processos e executando códigos conforme a necessidade de cada etapa.

## Referência

[Documentação oficial AWS — Integração com Lambda](https://docs.aws.amazon.com/step-functions/latest/dg/connect-lambda.html)

**Observação:** exemplo desenvolvido para fins de documentação e estudo.
