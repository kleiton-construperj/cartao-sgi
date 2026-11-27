# Cartão SGI – Construperj

Página de consulta do Cartão SGI (ISO 9001, 14001 e 45001), publicada pelo GitHub Pages.

- Todas as áreas: https://kleiton-construperj.github.io/cartao-sgi/
- Só uma área: acrescente `#so-` + a área no fim do link, por exemplo `#so-almoxarifado`.
  Áreas: operacional, sst, meio-ambiente, almoxarifado, suprimentos, frotas, rh, dp, financeiro, comercial, ti, sgi.

## Como atualizar

O conteúdo fica todo no arquivo `index.html`:

- textos de cada área: lista `const areas = [...]`;
- perguntas do Minuto SGI: objeto `const quiz = {...}`.

Peça a atualização ao Claude ("atualize o cartão SGI no GitHub: ..."), ou edite o `index.html` aqui no GitHub (ícone de lápis) e clique em **Commit changes**. O site se atualiza sozinho em 1 a 2 minutos.

Esta versão é pública e só para consulta: não registra respostas e não traz nomes de clientes.
A versão interna, que registra as respostas do Minuto SGI, fica na Intranet (pasta Minuto-SGI).
