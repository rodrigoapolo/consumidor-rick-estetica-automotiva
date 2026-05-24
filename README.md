# Consumidor Ordem de Servico - Docker (prod)

## Requisitos
- Docker
- Arquivo de credenciais do Google Calendar (`calendar-service-account.json`) fora da imagem

## Variaveis de ambiente
Use o arquivo `.env.prod` no root do projeto.

Campos obrigatorios (prod):
- `DB_URL`
- `DB_USERNAME`
- `DB_PASSWORD`
- `RABBITMQ_HOST`
- `RABBITMQ_PORT`
- `RABBITMQ_USER`
- `RABBITMQ_PASSWORD`
- `CALENDARIO_EMAIL`
- `GOOGLE_CREDENTIALS_FILE`

Campos opcionais:
- `GOOGLE_TOKENS_PATH`
- `JAVA_OPTS`

## Build da imagem
```powershell
docker build -t consumidor-ordem-servico:prod .
```

## Dependencia local (librabbitmq)
O build usa o jar local em `libs/com/automotiva/estetica/rick/librabbitmq/1.0-SNAPSHOT/librabbitmq-1.0-SNAPSHOT.jar`.
Se voce atualizar essa dependencia, substitua o jar antes do `docker build`.

## Run com .env e credencial montada
```powershell
docker run --rm \
  --env-file .env.prod \
  -v C:\caminho\para\calendar-service-account.json:/run/secrets/calendar-service-account.json \
  -p 8081:8081 \
  consumidor-ordem-servico:prod
```

## Observacoes
- `GOOGLE_CREDENTIALS_FILE` deve apontar para o arquivo montado, por exemplo: `/run/secrets/calendar-service-account.json`.
- O profile `prod` fica ativo via `SPRING_PROFILES_ACTIVE=prod` no Dockerfile.
- Se MySQL e RabbitMQ estao em containers, use os nomes dos services na mesma rede (ex.: `mysql` e `rabbitmq`).
