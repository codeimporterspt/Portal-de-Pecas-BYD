# Portal de Disponibilidade de Peças BYD

Site estático (GitHub Pages) para consultar o stock disponível de peças BYD por referência.

## Como funciona
- O `index.html` lê diretamente o ficheiro `BYD.PARTS.AVAILABILITY.REPORT.POR.xlsx` que está no repositório.
- É usada a primeira folha do Excel (**sheet1**), que tem uma linha por lote / armazém / qualidade de cada referência.
- A tabela mostra:
  - **Referência** → coluna `SKU code`;
  - **Unidades Disponíveis** → soma de todos os valores da coluna `available stock` dessa referência.
  Clique no cabeçalho das unidades para alternar a ordenação (↓ maior primeiro / ↑ menor primeiro).
- As colunas são encontradas pelo nome do cabeçalho, por isso a ordem das colunas pode mudar.
- A leitura do Excel é feita no navegador com a biblioteca SheetJS (`vendor/xlsx.full.min.js`, licença Apache-2.0).
- A página verifica de 5 em 5 minutos se foi publicado um Excel novo e atualiza-se sozinha.

## Atualizar os dados
Substitua o `BYD.PARTS.AVAILABILITY.REPORT.POR.xlsx` no repositório por uma versão nova, com o mesmo nome e a mesma estrutura:
- no site do GitHub: **Add file → Upload files**, arraste o Excel e clique em **Commit changes**; ou
- com o GitHub Desktop / git: copie o ficheiro para a pasta, faça *commit* e *push*.

O GitHub Pages volta a publicar o site em cerca de 1 minuto.

## Publicar no GitHub Pages (primeira vez)
1. Envie estes ficheiros para o repositório (`index.html`, `BYD.PARTS.AVAILABILITY.REPORT.POR.xlsx`, `logo.png`, `vendor/`, `.nojekyll`, `.gitignore`, `README.md`).
2. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, pasta `/ (root)` → **Save**.
3. O site fica disponível em `https://<utilizador>.github.io/<repositorio>/`.

## Logótipo
O logótipo é o ficheiro `logo.png` na raiz do repositório. Sem ele aparece o texto "BYD".

## Nota
Abrir o `index.html` diretamente da pasta (file://) não funciona, porque o navegador bloqueia a leitura do Excel.
Para testar localmente: `python -m http.server` na pasta e abrir http://localhost:8000.
