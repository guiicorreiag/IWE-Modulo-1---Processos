# IWE — Módulo I: Processos de Soldagem

Página estática otimizada para leitura no celular e pronta para GitHub Pages.

## Arquivos principais

- `index.html` — página principal do material.
- `manifest.webmanifest` — configuração de PWA/atalho na tela inicial.
- `sw.js` — service worker para cache offline após a primeira abertura.
- `offline.html` — tela simples de fallback offline.
- `icons/` — ícones usados pelo navegador e pelo celular.
- `.nojekyll` — impede que o GitHub Pages tente processar o site com Jekyll.

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub, por exemplo `iwe-processos`.
2. Envie todos os arquivos deste pacote para a raiz do repositório.
3. Vá em **Settings > Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/(root)`.
6. Clique em **Save**.
7. Após o deploy, a página ficará em algo como:
   `https://SEU_USUARIO.github.io/NOME_DO_REPOSITORIO/`

## Como usar no iPhone

1. Abra o link no Safari.
2. Toque no botão de compartilhar.
3. Escolha **Adicionar à Tela de Início**.

Depois da primeira abertura, o material tende a funcionar offline pelo cache do navegador.
