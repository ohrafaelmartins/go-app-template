# go-app-model

Modelo de repositório para aplicações Go (Golang).

## Estrutura

- `cmd/` - Point de entrada das aplicações
- `internal/` - Código interno da aplicação
- `pkg/` - Pacotes compartilháveis
- `web/` - Servidores web e APIs
- `scripts/` - Scripts de build, deploy, etc.

## Como usar

1. Clone este repositório
2. Rode `go mod tidy`
3. Adicione seus packages e código em `cmd/` ou `web/`
4. Construa com `go build ./...`
