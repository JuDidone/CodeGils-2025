Usuário ou Pi envia requisição para API Gateway.

API Gateway chama Lambda, que processa a lógica serverless.

Lambda:

Pode gravar dados processados no S3.

Pode acionar a EC2 para tarefas mais pesadas.

EC2: roda a aplicação principal, com armazenamento persistente no EBS.

Se precisar persistir dados estruturados: RDS (MySQL/PostgreSQL) com snapshots automáticos.

Tudo monitorado pelo CloudWatch.
