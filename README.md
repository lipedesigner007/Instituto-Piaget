# Instituto Piaget – site

Site estático (HTML puro). `index.html` fica na raiz e as imagens na pasta `imagens/`. Envie o CONTEÚDO desta pasta para a raiz do repositório e em Settings → Pages escolha "Deploy from a branch" → main → / (root).
`https://USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Publicar
1. Crie um repositório no GitHub e envie **todo** o conteúdo desta pasta (inclusive `.github` e `.nojekyll`) para a branch `main`.
2. Em **Settings → Pages → Build and deployment → Source**, escolha **GitHub Actions**
   (ou "Deploy from a branch" → `main` / `(root)`, e então o workflow é opcional).
3. Aguarde a aba **Actions** terminar; o endereço aparece em Settings → Pages.

## Observações
- O "Editar site" (editor visual) só existe dentro do Claude; no GitHub Pages ele fica oculto e o site aparece normalmente.
- Para editar o conteúdo depois, altere `index.html` diretamente.
- A matrícula usa `#matricula` e envia por WhatsApp (sem servidor).
