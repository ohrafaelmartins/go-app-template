# AGENTS.md — go-app-model

Este repositório serve como modelo base para novas aplicações Go. Todas as decisões de desenvolvimento devem seguir **Clean Code** e **Clean Architecture**.

## 📁 Estrutura Esperada

```
go-app-model/
├── cmd/                 # Point de entrada (um main.go por serviço)
├── internal/            # Lógica de domínio (entidades, usecases, repositórios)
├── pkg/                 # Pacotes compartilháveis/utilitários
├── web/                 # Camada de entrada (HTTP, gRPC, etc.)
└── go.mod
```

## 🛠️ Princípios Obrigatórios

- **Funções pequenas** (máximo 3-5 linhas), cada uma fazendo uma coisa só
- **Nomes descritivos** — sem `tmp`, `data`, `val`, `stuff`
- **Tratamento de erros** — verifique erros imediatamente após chamadas
- **Handlers finos** — apenas validar entrada e delegar a usecases
- **Early return** para validações de erro (evite aninhamento excessivo)
- **Interface segregation** — interfaces específicas e pequenas
- **Testes unitários** para toda função pública
- `gofmt` obrigatório — `golangci-lint` recomendado antes de commit

## ⚠️ Padrões PROIBIDOS

1. Lógica de negócio em handlers/controllers
2. Mais de 3 parâmetros em funções (agrupe em struct)
3. Variáveis globais para compartilhar estado
4. `if` aninhado excessivo — use early return ou ternários simples

## 🚀 Workflow Recomendado

1. Defina a entidade (struct com regra de negócio pura)
2. Crie o usecase (órchestration, chama repositórios)
3. Defina a interface de repositório
4. Implemente o repositório (conexão com banco/dados)
5. Crie o handler (HTTP → usecase)
6. Escreva testes unitários
7. Build e test: `go build ./...` e `go test ./...`
8. Configure o Dockerfile com build multi-stage e imagem distroless (< 2MB objetivo)

---

## 🐳 Docker & Container Best Practices (Resumo)

- **Multi-stage build**: Separe stage de build da stage de runtime
- **Distroless**: Use `gcr.io/distroless/base-debian12` ou `gcr.io/distroless/static`
- **CGO_ENABLED=0**: Compilação estática para imagens menores e mais seguras
- **Objetivo**: Imagem final < 25MB (idealmente < 2MB para apps simples)
- **Sem shell**: Imagens distroless não têm bash/sh (intencional para segurança)
- **Sem `latest`**: Use tags de commit ou versão semântica

---

## ♻️ Princípios de Reuso e DRY (Don't Repeat Yourself)

### Conceitos Fundamentais
- **DRY (Don't Repeat Yourself)**: "Every piece of knowledge must have a single, unambiguous, authoritative representation"
- **Reuso**: Maximizar código reutilizável, minimizar redundância
- **SINGLE SOURCE OF TRUTH**: Uma única representação para qualquer conhecimento/regra

### Práticas em Go

1. **Utility Packages** (`pkg/`)
   - Funções puras usadas em múltiplos lugares
   - Ex: `math`, `strings`, `validators`, `helpers`

2. **Interfaces** (`internal/repository/`)
   - Contratos reutilizáveis entre projects
   - Facilitam mocking em testes e mudança de implementação

3. **Middleware** (`web/middleware/`)
   - Logging, recovery, auth, CORS - reutilizáveis em qualquer servidor HTTP

4. **Configurações** (`pkg/config/`)
   - Load via viper/env, usada em todo app

5. **Erros Padronizados** (`internal/errors/`)
   - Erros definidos uma vez, usados em toda aplicação

### Checklist Rápido
- [ ] Lógica duplicada? → Extrair em função/utility
- [ ] Mesma validação em vários lugares? → Middleware
- [ ] Mesmas strings/errors? → Package de constantes
- [ ] Mesmos helpers? → pkg/utils

*Baseado nos princípios de Clean Code & Clean Architecture. Para mais detalhes, consulte ~/desktop/AGENTS.md.*