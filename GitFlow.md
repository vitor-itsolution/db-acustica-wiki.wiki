# 🧭 Git Flow — Guia Completo (com Mermaid + ASCII)

O **Git Flow** é um modelo de ramificação que organiza o ciclo de vida do desenvolvimento de software, definindo papéis claros para cada tipo de branch. Ele favorece previsibilidade, versionamento e integração com CI/CD.

---

## 🌳 Estrutura Principal de Branches

| Branch | Função | Criação a partir de | Merge para | Observação |
|:--------|:--------|:--------------------|:------------|:-------------|
| **main** | Contém o código de produção | — | — | Cada commit em `main` deve representar uma **versão estável em produção** |
| **develop** | Integração para a próxima release | `main` | `release` | Base para novas features e integrações |

---

## ⚙️ Branches de Suporte

| Tipo | Função | Criação a partir de | Merge para | Nome Exemplo |
|:------|:--------|:--------------------|:------------|:--------------|
| **feature/** | Novas funcionalidades | `develop` | `develop` | `feature/login-api` |
| **release/** | Preparação de versão | `develop` | `main` e `develop` | `release/2.0.0` |
| **hotfix/** | Correção crítica em produção | `main` | `main` e `develop` | `hotfix/fix-login-error` |

---

## 🔁 Fluxo de Trabalho (ASCII)

```plaintext
        ┌────────────────────────────────────────────┐
        │                PRODUÇÃO                    │
        └────────────────────────────────────────────┘
                           │
                           ▼
                      ┌──────────┐
                      │  main    │
                      └──────────┘
                           ▲
           ┌───────────────┼────────────────┐
           │                                   │
           │                                   │
           │                         ┌─────────┴─────────┐
           │                         │     hotfix/*       │
           │                         └────────────────────┘
           │                                   ▲
           │                                   │
           │                         (Criada a partir da main)
           │
           │
       ┌──────────┐
       │ develop  │ ←────────────┐
       └──────────┘              │
           ▲                     │
           │                     │
  ┌────────┴──────────┐    ┌─────┴───────┐
  │   feature/*       │    │  release/*   │
  └───────────────────┘    └──────────────┘
   ↑         ↑                    ↑
   │         │                    │
(Criadas a partir da develop)  (Criada a partir da develop)
```

---

## 🗺️ Diagrama (Mermaid — gitGraph)

> Visual interativo que mostra a **origem de criação** das branches `feature`, `release` e `hotfix` e seus merges típicos.

```mermaid
gitGraph:
  options
    {
      "showCommitLabel": true,
      "mainBranchName": "main"
    }
  end

  commit id: "Prod 1.9.0"
  branch develop
  commit id: "Integrações"

  # feature/* nasce de develop
  branch feature/login
  commit id: "feat: login"
  commit id: "tests: login"
  checkout develop
  merge feature/login tag: "merge feature"

  # release/* nasce de develop
  branch release/2.0.0
  commit id: "prep: 2.0.0"

  # merge release -> main (tag)
  checkout main
  merge release/2.0.0 tag: "2.0.0"

  # sincroniza develop com release finalizada
  checkout develop
  merge release/2.0.0 tag: "back-merge"

  # hotfix/* nasce de main
  checkout main
  branch hotfix/fix-login
  commit id: "fix: login em prod"

  # merge hotfix -> main (tag) e -> develop
  checkout main
  merge hotfix/fix-login tag: "2.0.1"
  checkout develop
  merge hotfix/fix-login tag: "sync hotfix"
```

---

## 🚀 Passo a Passo Resumido

1. **Feature**
   - Criada a partir de `develop`
   - Merge de volta em `develop`
2. **Release**
   - Criada a partir de `develop` quando a versão está estabilizada
   - Merge em `main` (com tag) e **back-merge** em `develop`
3. **Hotfix**
   - Criada a partir de `main` para corrigir produção
   - Merge em `main` (com nova tag) **e** em `develop`

---

## 🧩 Exemplo de Comandos

```bash
# Feature
git checkout develop
git checkout -b feature/nova-funcionalidade
# ... commits ...
git checkout develop
git merge --no-ff feature/nova-funcionalidade
git branch -d feature/nova-funcionalidade

# Release
git checkout develop
git checkout -b release/2.0.0
# ... testes e ajustes ...
git checkout main
git merge --no-ff release/2.0.0
git tag -a 2.0.0 -m "Release 2.0.0"
git checkout develop
git merge --no-ff release/2.0.0
git branch -d release/2.0.0

# Hotfix
git checkout main
git checkout -b hotfix/fix-login
# ... correções ...
git checkout main
git merge --no-ff hotfix/fix-login
git tag -a 2.0.1 -m "Hotfix 2.0.1"
git checkout develop
git merge --no-ff hotfix/fix-login
git branch -d hotfix/fix-login
```

---

## ✅ Boas Práticas

- Use `--no-ff` para manter o histórico de merges explícito.
- Nomeie branches com **padrões claros** (`feature/*`, `hotfix/*`, `release/*`).
- **Tagueie** releases em `main` (ex.: `v2.0.0`).
- Automatize validações em PRs via **CI** (lint, testes, SAST).
- Proteja `main` e `develop` com **branch protection** e **review obrigatório**.

---

> ✍️ **Autor:** Vitor Coelho Rafael  
> **Objetivo:** Material de apoio para reunião técnica — Git Flow  
> **Formato:** Markdown técnico com Mermaid + ASCII
