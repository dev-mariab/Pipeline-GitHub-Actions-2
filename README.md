Este projeto demonstra a implementação de pipelines CI/CD usando GitHub Actions.

## Workflows Implementados

### 1. Primeiro Workflow (`ci.yml`)

- Trigger: Push e Pull Requests
- Jobs:
  - Checkout do código
  - Setup Node.js
  - Instalação de dependências
  - Execução de testes
  - Listagem de arquivos
  - Upload de artefatos

### 2. Pipeline (`node-ci.yml`)

- Trigger: Diário (8h) e manual
- Jobs: Verificação de qualidade do código

## Como testar

1. Faça um push para o repositório
2. Acesse "Actions" no GitHub
3. Veja a execução em tempo real
