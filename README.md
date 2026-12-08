# comparo-legal

Site do app Comparô no GitHub Pages: apresentação, termos de uso, política de privacidade e exclusão de conta.

Cada página existe em `pagina/index.html` e em `pagina.html` (cópia idêntica), para que
`/pagina`, `/pagina/` e `/pagina.html` respondam 200 com o conteúdo. Edite `pagina/index.html` e rode:

    for p in termos privacidade excluir-conta; do cp $p/index.html $p.html; done
