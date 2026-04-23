# Portfolio unificado (estático)

Este diretório contém o **hub** e os quatro portfólios numa única árvore (`/`, `/ftd/`, `/farol/`, `/pat/`, `/patdoc/`), gerado a partir do monorepo **Portfolio**.

## Como foi criado

Na pasta **Portfolio** (monorepo):

```bash
npm run preparar-unified-render
```

Isto corre o build unificado e copia tudo para **`portfolio-unified-render` ao lado de `Portfolio`** (mesmo nível de pastas).

## Novo repositório Git (para o Render)

Dentro desta pasta:

```bash
git init
git add .
git commit -m "Portfolio unificado — site estático"
```

Cria um repositório vazio no GitHub/GitLab, depois:

```bash
git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
git branch -M main
git push -u origin main
```

## Deploy no Render

1. [Dashboard Render](https://dashboard.render.com) → **New +** → **Static Site**.
2. Liga o repositório que acabaste de criar.
3. Configuração:
   - **Root Directory**: *(vazio)*
   - **Build Command**: deixa vazio ou `true` (ficheiros já estão no repo).
   - **Publish directory**: `.` (ponto = raiz)

Se usares **Blueprint**, coloca o ficheiro `render.yaml` (já incluído nesta pasta) na raiz do repositório — o Render lê as definições automaticamente.

## Atualizar o site

No monorepo **Portfolio**:

```bash
npm run preparar-unified-render
```

Entra outra vez nesta pasta (`portfolio-unified-render`), faz `git add -A`, `commit` e `push`.
