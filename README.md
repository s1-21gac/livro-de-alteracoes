# SiRAlt — Livro de Serviço do Cabo de Dia (site)

Site estático (GitHub Pages) do livro. Não contém dados: toda leitura e gravação vai para o
Apps Script indicado em `config.js` (`window.APP_API`).

Endereço: https://s1-21gac.github.io/siralt/

Arquivos: `index.html` (o app), `config.js` (endereço do servidor), `manifest.webmanifest` e
`icone-*.png` (instalar no celular), `.nojekyll`.

Para atualizar o site depois de mudar o app, gere de novo (`node docs/site-livro/gerar.js`) e
substitua os arquivos neste repositório. Para trocar o servidor, edite só o `config.js`.
