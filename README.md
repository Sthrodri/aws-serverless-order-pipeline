# AWS Serverless Order Pipeline (Event-Driven Architecture)

Estrutura do laboratório de processamento serverless de pedidos.

![Arquitetura do Projeto](docs/arquitetura.png)

## Sobre o Projeto

Este projeto implementa um **sistema de processamento de pedidos de e-commerce 100% serverless e orientado a eventos (Event-Driven Architecture)** na AWS. O objetivo é resolver o desafio de receber, validar, processar e atualizar pedidos de forma assíncrona, escalável e desacoplada, sem depender de servidores dedicados rodando continuamente.

Na prática, o pipeline simula o back-end de operações de pedidos de uma loja ou plataforma:

* **Recebimento multicanal:** Aceita pedidos tanto em tempo real (via requisições HTTP em uma API REST) quanto em lote (via upload de arquivos JSON de sistemas externos em um bucket S3).
* **Garantia de ordem e desacoplamento:** Utiliza filas SQS FIFO para impedir duplicidade e manter a sequência correta dos pedidos, separando a camada de entrada da camada de processamento.
* **Gerenciamento completo do ciclo de vida:** Através de um barramento central de eventos (EventBridge), o sistema roteia cada ação de negócio para um microsserviço isolado — criando novos pedidos, alterando itens ou cancelando pedidos já registrados no banco NoSQL (DynamoDB).
* **Resiliência e auditoria:** Conta com Dead Letter Queues (DLQs) em todas as filas para isolar falhas de processamento, histórico de auditoria de arquivos no DynamoDB e alertas automáticos por e-mail (SNS) em caso de arquivos corrompidos ou fora do padrão.



## Diretórios

- `src/`: funções Lambda em Python.
- `iam-policies/`: modelos de políticas IAM.
- `eventbridge-rules/`: padrões de eventos do EventBridge.
- `payloads-teste/`: payloads JSON para testes.
- `docs/`: arquitetura e evidências dos testes em `prints-testes/`.

## Evidências da Infraestrutura e Execução

Abaixo estão os registros de configuração dos serviços AWS e os testes de execução realizados em cada etapa do pipeline:

### 1. Ingestão via API Gateway (`POST /pedidos`)
Configuração do recurso `/pedidos` no Amazon API Gateway utilizando integração proxy (`Lambda Proxy Integration`) conectada diretamente à função `pre-validacao-lambda`:

![API Gateway](docs/prints-testes/01-api-gateway.jpg)

Teste de envio de um novo pedido via terminal (`curl`), retornando HTTP `200 OK` e o `sqsMessageId` gerado após o enfileiramento na fila FIFO:

![Teste API](docs/prints-testes/02-teste-api-curl.png)

---

### 2. Ingestão em Lote via Amazon S3 (Data Lake)
Bucket `datalake-arquivos` configurado para disparar eventos de criação de objeto (`.json`) para a fila SQS, contendo os arquivos de teste válidos e com erro de schema:

![Bucket S3](docs/prints-testes/11-s3-bucket-objects.png)

---

### 3. Mensageria e Tolerância a Falhas (Amazon SQS & DLQs)
Filas Standard configuradas para os fluxos de cancelamento e alteração de pedidos, cada uma associada à sua respectiva Dead Letter Queue (DLQ) para retenção de mensagens após falhas de processamento:

![Filas SQS](docs/prints-testes/03-sqs-filas-dlqs.png)

---

### 4. Notificação de Erros de Validação (Amazon SNS)
Tópico SNS `notificacao-erro-arquivos` com assinatura via e-mail confirmada para disparo automático de alertas quando um arquivo enviado ao S3 falha na validação de JSON ou schema:

![Tópico SNS](docs/prints-testes/04-sns-topico.jpg)

Exemplo de alerta recebido por e-mail após o upload do arquivo `arquivo_schema_invalido.json` sem a chave obrigatória `lista_pedidos`:

![Alerta SNS](docs/prints-testes/05-sns-email-erro.jpg)

---

### 5. Roteamento Orientado a Eventos (Amazon EventBridge)
Barramento customizado `pedidos-event-bus` com as três regras ativas (`novo-pedido-validado-rule`, `cancela-pedido-rule` e `altera-pedido-rule`) que filtram os eventos pelo `source` e `detail-type` e os direcionam para suas filas SQS dedicadas:

![EventBridge](docs/prints-testes/06-eventbridge-rules.jpg)

---

### 6. Processamento Serverless (AWS Lambda)
As seis funções Lambda implementadas em Python 3.12 (`boto3`) responsáveis pela pré-validação, validação de arquivos S3, validação de pedidos, processamento central, cancelamento e alteração:

![Funções Lambda](docs/prints-testes/10-lambda-functions.png)

---

### 7. Persistência NoSQL (Amazon DynamoDB)
Tabelas `pedidos-db` (armazenamento do estado atual e itens de cada pedido) e `controle-arquivos-historico` (auditoria dos arquivos processados via S3) configuradas em modo On-Demand:

![DynamoDB](docs/prints-testes/07-dynamodb-tables.png)

---

### 8. Observabilidade e Logs (Amazon CloudWatch)
Log Groups criados automaticamente no CloudWatch para monitoramento de cada função Lambda da arquitetura:

![Log Groups](docs/prints-testes/08-cloudwatch-log-groups.png)

Detalhamento da execução da função `validacao-pedidos-lambda`, confirmando o consumo da fila SQS FIFO, a validação do pedido e a publicação do evento no EventBridge (`FailedEntryCount: 0`):

![CloudWatch Logs](docs/prints-testes/09-cloudwatch-log-events.png)

> Obs.: Os recursos AWS foram encerrados após a validação para evitar custos; todo o código e as evidências estão preservados neste repositório.