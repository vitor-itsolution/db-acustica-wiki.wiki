# 🧭 Git Flow

O **Git Flow** organiza o ciclo de vida do desenvolvimento definindo papéis e origens para cada tipo de branch. Abaixo, ASCII + Mermaid mostrando **de onde nascem** `feature`, `release` e `hotfix`.

---

## 🌳 Estrutura Principal

| Branch | Função | Criação a partir de | Merge para | Observação |
|:--|:--|:--|:--|:--|
| **main** | Produção | — | — | Cada tag em `main` é uma release |
| **develop** | Integração para próxima release | `main` | `release` | Base para **features** |

## ⚙️ Branches de Suporte

| Tipo | Função | Criação a partir de | Merge para | Exemplo |
|:--|:--|:--|:--|:--|
| **feature/** | Nova funcionalidade | `develop` | `develop` | `feature/login-api` |
| **release/** | Preparar versão | `develop` | `main` e `develop` | `release/2.0.0` |
| **hotfix/** | Correção crítica em produção | `main` | `main` e `develop` | `hotfix/fix-login` |

---

## 🔁 Visão ASCII (origens)

```plaintext
          PRODUÇÃO
             │
          ┌───────┐
          │ main  │◄─────────────── merge release/*, hotfix/*
          └───────┘
             ▲  ▲
     hotfix/*│  │tag
     (from main) │
                 │
          ┌───────┐
          │develop│◄─────────────── merge feature/* e back-merge de release/*
          └───────┘
            ▲    ▲
   feature/*│    │release/*
 (from develop) (from develop)
```

---

## 🗺️ Diagrama Mermaid (gitGraph)

> Compatível com GitHub/GitLab/Obsidian. **Sem comentários no bloco**, apenas instruções suportadas.

```mermaid
gitGraph
   commit id: "prod-1.9.0"
   branch develop
   commit id: "integrações"

   branch feature/login
   commit id: "feat: login"
   commit id: "tests"
   checkout develop
   merge feature/login

   branch release/2.0.0
   commit id: "hardening 2.0.0"

   checkout main
   merge release/2.0.0 tag: "v2.0.0"

   checkout develop
   merge release/2.0.0

   checkout main
   branch hotfix/fix-login
   commit id: "fix login prod"

   checkout main
   merge hotfix/fix-login tag: "v2.0.1"

   checkout develop
   merge hotfix/fix-login
```

---

## 🧩 Comandos úteis

```bash
# Feature
git checkout develop && git checkout -b feature/minha-feature
# ... commits ...
git checkout develop && git merge --no-ff feature/minha-feature && git branch -d feature/minha-feature

# Release
git checkout develop && git checkout -b release/2.0.0
# ... testes/notes/changelog ...
git checkout main && git merge --no-ff release/2.0.0 && git tag -a v2.0.0 -m "Release 2.0.0"
git checkout develop && git merge --no-ff release/2.0.0 && git branch -d release/2.0.0

# Hotfix
git checkout main && git checkout -b hotfix/fix-critico
# ... correções ...
git checkout main && git merge --no-ff hotfix/fix-critico && git tag -a v2.0.1 -m "Hotfix 2.0.1"
git checkout develop && git merge --no-ff hotfix/fix-critico && git branch -d hotfix/fix-critico
```

---

## ✅ Boas práticas

- Use `--no-ff` para manter histórico de merge explícito.
- Padronize nomes (`feature/*`, `release/*`, `hotfix/*`).
- Proteja `main`/`develop` com reviews e políticas.
- Gere tag em `main` a cada release (`vX.Y.Z`).

---

## 📚 Referências Bibliográficas

1. Driessen, Vincent. *A successful Git branching model*. Disponível em: [https://nvie.com/posts/a-successful-git-branching-model/](https://nvie.com/posts/a-successful-git-branching-model/).  
2. Chacon, Scott; Straub, Ben. *Pro Git* (2ª edição). Apress, 2014. Disponível em: [https://git-scm.com/book/en/v2](https://git-scm.com/book/en/v2).  
3. Atlassian. *Comparing Git Workflows: Git Flow, GitHub Flow, and Trunk-Based Development*. Atlassian Documentation, 2023. Disponível em: [https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).  
4. Git SCM. *Git Branching — Branching Workflows*. Git Documentation. Disponível em: [https://git-scm.com/docs/git-branch](https://git-scm.com/docs/git-branch).  
5. Microsoft Learn. *Adopt Git branching strategies in DevOps*. Microsoft, 2024. Disponível em: [https://learn.microsoft.com/en-us/devops/develop/git/branching-strategies](https://learn.microsoft.com/en-us/devops/develop/git/branching-strategies).  

---
