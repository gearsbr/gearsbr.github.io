# G.O.U.L. — Official Website (`gearsbr.github.io`)

Portal oficial da linguagem de programação **[G.O.U.L.](https://github.com/gearsbr/G.O.U.L)** (*GEARS. Operational & Universal Language*), **gerado 100% nativamente em G.O.U.L.** através de [`site.gu`](./site.gu).

- **Raiz:** https://gearsbr.github.io/
- **Português (`/pt`):** https://gearsbr.github.io/pt/
- **English (`/en`):** https://gearsbr.github.io/en/
- **Código-fonte do site (G.O.U.L.):** https://gearsbr.github.io/site.gu
- **Repositório do Compilador:** https://github.com/gearsbr/G.O.U.L

## Como Reconstruir o Site com G.O.U.L.

Navegadores e o GitHub Pages renderizam `.html` e `.xml`, então todo o conteúdo do site é escrito em **`site.gu`** e compilado/gerado nativamente pelo `goul` (sem Node, Python, Jekyll ou Hugo):

```bash
goul site.gu
```

Esse único comando gera instantaneamente `index.html`, `pt/index.html`, `en/index.html`, `sitemap.xml` e `robots.txt`.

## Estrutura

```text
gearsbr.github.io/
├── site.gu                       # Fonte única do site em G.O.U.L. (gera HTML + XML)
├── index.html                    # Saída gerada por site.gu (raiz)
├── pt/index.html                 # Saída gerada por site.gu (/pt)
├── en/index.html                 # Saída gerada por site.gu (/en)
├── sitemap.xml                   # Saída gerada por site.gu
├── robots.txt                    # Saída gerada por site.gu
├── favicon.ico                   # Ícone oficial da engrenagem GEARS.
├── google*.html                  # Verificação do Google Search Console
├── LICENSE                       # Licença MIT
└── README.md                     # Este documento
```
