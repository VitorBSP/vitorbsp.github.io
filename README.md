# vitorbsp.github.io

Site de usuário do GitHub Pages. Serve a raiz de `https://vitorbsp.github.io/`.

O app fica em outro repositório, [VitorBSP/viajador](https://github.com/VitorBSP/viajador), publicado em `https://vitorbsp.github.io/viajador/`. Este repositório só existe para o que precisa ficar na raiz do domínio:

- `index.html`: leva quem abrir a raiz para o Viajador.
- `.nojekyll`: faz o GitHub Pages publicar pastas que começam com ponto, como `.well-known`.
- `.well-known/assetlinks.json` (ainda não existe): liga o app da Play Store (TWA) ao site, para ele abrir sem a barra de endereço. Entra depois do primeiro envio do app ao Play Console, com o SHA-256 da chave de assinatura que o Console mostrar. Ver o card cerebro-operacao#205.
