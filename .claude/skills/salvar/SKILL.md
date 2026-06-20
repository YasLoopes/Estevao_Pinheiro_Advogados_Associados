---
name: salvar
description: >
  Salva o trabalho no GitHub (commit + push). Na primeira vez configura o repositório
  remoto. Use quando o usuário disser "salvar", "salva no github", "commit", "push", "/salvar"
  ou pedir backup do trabalho.
---

# /salvar — Salvar no GitHub

Skill de uma função só: garantir que o trabalho do usuário está no GitHub. Fácil pra quem nunca usou git.

## Workflow

### Primeira vez (repositório não inicializado)

Detectar com `git rev-parse --is-inside-work-tree`. Se falhar:

1. Perguntar:
   > "Esse é o primeiro syncar. Você já tem um repositório criado no GitHub pra esse workspace?
   > 1. Sim, me passa a URL (ex: https://github.com/usuario/nome.git)
   > 2. Não, vou criar agora — me dá um nome pro repositório (ex: ep-advogados-associados)"

2. **Se opção 1:** rodar `git init`, `git add .`, `git commit -m "Setup inicial do projeto"`, `git branch -M main`, `git remote add origin <URL>`, `git push -u origin main`.

3. **Se opção 2:** verificar se o `gh` CLI está instalado (`gh --version`). 
   - Se sim: rodar `git init`, criar commit inicial, e `gh repo create <nome> --private --source=. --push`.
   - Se não: instruir o usuário a instalar `gh` (https://cli.github.com/) ou criar o repo manualmente em github.com/new e voltar com a URL.

### Commits seguintes (já configurado)

1. Rodar `git status`. Se não tiver mudanças, responder "Tá tudo sincronizado, sem mudança nova" e parar.

2. Verificar branch atual com `git branch --show-current`.
   - Se estiver em `main`: avisar antes de continuar:
     > "Você está na branch main (produção). Normalmente mudanças vão para dev primeiro. Comitar aqui vai a ar direto. Continuar mesmo assim?"
   - Se estiver em `dev` ou outra branch: prosseguir normalmente.

3. Mostrar o `git status` curto pro usuário e perguntar:
   > "Vou comitar tudo isso. Quer descrever a mudança em uma frase ou usa o resumo automático?"

4. Se o usuário fornecer mensagem, usar. Se não, gerar uma mensagem baseada nos arquivos alterados (1 linha, formato: "Atualiza X" ou "Adiciona Y" ou "Cria proposta pra cliente Z").

5. `git add .` → `git commit -m "<mensagem>"` → `git push`.

6. Confirmar com link do repositório:
   > "Salvo em dev. Quando quiser publicar em produção: `/salvar publicar`"

### Publicar em produção (`/salvar publicar`)

Quando o usuário disser "publicar", "jogar em produção", "deploiar" ou usar `/salvar publicar`:

1. Verificar que está em `dev` e que não há mudanças pendentes (`git status`).
   Se houver mudanças não commitadas: salvar primeiro antes de publicar.

2. Mostrar resumo do que vai para produção:
   ```
   git log main..dev --oneline
   ```
   > "Esses commits vão para produção: [lista]. Confirma?"

3. Após confirmação:
   ```
   git checkout main
   git merge dev --no-ff -m "deploy: merge dev → main"
   git push origin main
   git checkout dev
   ```

4. Confirmar:
   > "Publicado. GitHub Pages vai atualizar em ~1 min. URL: <URL do site>"

## Regras

- Nunca usar `--force` sem o usuário pedir explicitamente
- Nunca rodar `git reset --hard` ou outras destrutivas sem confirmação clara
- Se o push falhar por divergência (alguém comitou no remoto), avisar o usuário e oferecer `git pull --rebase` antes de tentar de novo
- Se o usuário ainda não tiver `git` configurado (`user.name` / `user.email`), perguntar e configurar com `git config --global` na primeira vez
