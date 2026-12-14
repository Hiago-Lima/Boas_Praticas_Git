# Boas_Praticas_Diretorio

Referência direta de boas práticas para versionamento com **Git**, estratégia de **branches**, colaboração no **GitHub** e **CI/CD**.

---

## Sumário

- [Comandos do Git](#comandos-do-git)
- [Estratégia de Branches](#estratégia-de-branches)
- [Colaboração no GitHub e Fluxo](#colaboração-no-github-e-fluxo)
- [CI/CD](#cicd)

---

## Comandos do Git

### Repositório e Sincronização Remota

| Comando | Função |
| :--- | :--- |
| `git init` | Inicia um repositório Git local. |
| `git clone <url>` | Clona um repositório remoto para a máquina local. |
| `git remote -v` | Lista os repositórios remotos vinculados. |
| `git remote add origin <url>` | Vincula o repositório local a um remoto. |
| `git fetch` | Baixa atualizações do remoto sem mesclar localmente. |
| `git pull` | Baixa e mescla atualizações do remoto na branch atual. |
| `git push` | Envia os commits locais para o remoto. |
| `git push -u origin <branch>` | Envia a branch ao remoto e define o rastreamento padrão. |

### Status, Stage e Commits

| Comando | Função |
| :--- | :--- |
| `git status` | Mostra arquivos modificados, adicionados e não rastreados. |
| `git diff` | Exibe diferenças das alterações ainda não commitadas. |
| `git add <arquivo>` | Prepara um arquivo específico para commit. |
| `git add .` | Prepara todos os arquivos alterados para commit. |
| `git commit -m "mensagem"` | Registra as alterações preparadas no histórico. |
| `git log` | Lista o histórico de commits. |

### Branches, Merge e Correções

| Comando | Função |
| :--- | :--- |
| `git branch <branch>` | Cria uma nova branch. |
| `git checkout <branch>` | Troca para a branch informada. |
| `git checkout -b <branch>` | Cria e troca para a nova branch. |
| `git merge <branch>` | Mescla a branch informada na branch atual. |
| `git stash` | Guarda alterações locais temporariamente sem commitar. |
| `git stash pop` | Restaura e remove da pilha o último `stash` salvo. |
| `git restore <arquivo>` | Descarta alterações locais não commitadas no arquivo. |
| `git revert <hash>` | Cria um novo commit desfazendo um commit específico. |

---

## Estratégia de Branches

### Branches Principais

- **`main` (ou `master`) — Produção:** Contém apenas código estável e pronto para produção. Só recebe merges após testes e revisões.
- **`develop` — Desenvolvimento:** Centraliza novas funcionalidades e correções. Deve ser atualizada regularmente com a `main`/`master`.

### Branches de Suporte

> Branches auxiliares para isolar entregas, correções e versões anteriores sem comprometer a branch principal.

- **`feature/*`:** Desenvolve novas funcionalidades. Mescla de volta para `develop`.
- **`release/*` — Homologação:** Prepara uma nova versão para lançamento. Mescla para `main`/`master` e `develop`.
- **`hotfix/*`:** Corrige falhas críticas em produção. Mescla para `main`/`master` e `develop`.
- **Correções em versões anteriores:** Branches criadas para corrigir bugs em versões antigas devem ser mescladas de volta para `main`/`master` após a correção.

---

## Colaboração no GitHub e Fluxo

- **Pull Request (PR):** Solicitação de merge entre branches usada para revisar código e validar alterações antes da integração.

```text
feature ──▶ develop ──▶ release ──▶ main (master)
```

```mermaid
flowchart LR
    F["feature/*"] --> D["develop"]
    D --> R["release/* (homologação)"]
    R --> M["main / master (produção)"]
    R -.-> D
    H["hotfix/*"] --> M
    H -.-> D
```

---

## CI/CD

Conjunto de práticas para automatizar integração, testes e entrega de código, garantindo deploys mais rápidos e confiáveis.

- **CI (*Continuous Integration* / Integração Contínua):** Integração frequente do código da equipe em repositório compartilhado para detectar falhas cedo e manter o sistema funcional.
- **CD (*Continuous Delivery* / Entrega Contínua):** Garante que o software esteja sempre testado e pronto para lançamento em produção.
- **CD (*Continuous Deployment* / Implantação Contínua):** Automatiza também o deploy final em produção sem intervenção manual.

**Ferramentas comuns:** GitHub Actions, GitLab CI/CD, Jenkins, CircleCI e Travis CI (automatizam builds, testes e deploys).
