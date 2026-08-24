# Guia de Desenvolvimento - CodeFactory Solutions

Este documento contém as diretrizes e padrões de desenvolvimento para a equipe DevOps da CodeFactory Solutions.

---

## 1. Convenção de Commits (Conventional Commits)
Todos os integrantes devem utilizar mensagens de commit padronizadas:
- `feat:` Inclusão de novas funcionalidades na aplicação.
- `fix:` Correção de bugs ou erros no código.
- `docs:` Alterações na documentação (README, Wiki, etc.).
- `ci:` Alterações nos arquivos de esteira de integração contínua (GitHub Actions).
- `docker:` Atualizações na infraestrutura em container.

---

## 2. Estrutura e Fluxo de Branches
- **`main`**: Branch principal e estável de produção.
- **`desenvolvimento`**: Branch de integração contínua para mesclagem de novas demandas.
- **`feature/*`**: Branches curtas criadas a partir de `desenvolvimento` para implementação de tarefas específicas.

---

## 3. Ambientes e Containerização
O ambiente de desenvolvimento roda via **Docker** em porta mapeada (`8080:80`) garantindo paridade entre o ambiente local e a nuvem.