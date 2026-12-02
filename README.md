# Modelo de Site no GitHub Pages para Listas CASA JK

Este diretório contém um modelo pronto para você hospedar suas próprias listas `.m3u`, catálogos `.json` de rádios/canais e manifestos no **GitHub Pages** (gratuito com HTTPS), de forma semelhante a sites `*.pages.dev`.

## Como publicar no GitHub Pages (Passo a Passo)

1. Crie uma conta (ou acesse a sua) em [github.com](https://github.com).
2. Clique em **New Repository**, dê um nome (ex.: `minhas-listas`) e marque como **Public**.
3. Envie todos os arquivos desta pasta (`index.html`, `lista.m3u`, `radios.json`, `manifest.json`) para a raiz do repositório.
4. Edite o arquivo `lista.m3u` (ou crie `canais.m3u`, `filmes.m3u`) e `radios.json` com seus próprios links autorizados.
5. No repositório do GitHub, acesse **Settings → Pages**.
6. Em **Build and deployment → Source**, selecione **Deploy from a branch**, escolha a branch `main` (`/ (root)`) e clique em **Save**.
7. Aguarde ~1 minuto. O GitHub exibirá o endereço do seu site, por exemplo:
   `https://SEU-USUARIO.github.io/minhas-listas/`

## Como usar no aplicativo CASA JK

- **Para listas de TV / Filmes / Séries:**
  Abra o CASA JK → **Configurações → Playlists → Adicionar Playlist → M3U-Link** e cole apenas a URL do seu site (`https://SEU-USUARIO.github.io/minhas-listas`) ou o link direto (`.../lista.m3u`). O CASA JK detecta automaticamente `lista.m3u`, `canais.m3u`, `filmes.m3u`, `playlist.m3u` e arquivos `.json`.
- **Para Rádios:**
  Vá na aba **Rádios** no menu lateral e informe a URL do seu `radios.json` ou coloque suas rádios no grupo `Rádios` dentro do seu `lista.m3u`.
- **Para Addons HTTP (padrão Stremio):**
  Vá em **Configurações → Addons Stremio** e cole a URL do seu `manifest.json`.
