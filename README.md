# CBBD Open Database

<p align="left">
  <a href="#resumo-técnico"><img src="https://img.shields.io/badge/Status-Parcial-yellow" alt="Status"></a> <img src="https://img.shields.io/badge/Registros-3385-blue" alt="Registros"> <a href="LICENSE"><img src="https://img.shields.io/badge/Licen%C3%A7a-CC_BY--NC--SA_4.0-lightgrey" alt="CC BY-NC-SA 4.0"></a>
</p>

Base de dados dos 3.385 trabalhos publicados nas 17 edições com anais digitais do Congresso Brasileiro de Biblioteconomia, Documentação e Ciência da Informação (CBBD, 1954–2026), promovido pela FEBAB.

---

## Resumo Técnico

| Atributo | Valor |
| :--- | :--- |
| **Fonte primária** | Repositório Omeka FEBAB, suplementos RBBD e Portal OJS de eventos FEBAB |
| **Cobertura** | `1954–2026` — `17/31` edições/anos |
| **Registros** | `3385` artigos (`100.0%` com PDF/arquivo, `96.6%` com resumo) |
| **Status** | 🟡 **Parcial** (`CI: OK`, 0 duplicados, SHA-256 verificado) |
| **Completude** | Autores `100.0%` · Resumos `96.6%` · Keywords `95.8%` · PDF `100.0%` |
| **Paridade de formatos** | 100% sincronizado (JSON, CSV e SQLite + FTS5) |
| **Preservação** | Hash SHA-256 em [`provenance.json`](provenance.json) · Zenodo: Pendente (quando disponível) |

---

## Cobertura por Ano / Edição

- **Edições / anos catalogados:** `17/31` (`54.8%`)  
- **Lacunas identificadas:** 14 edição(ões) ausente(s) na fonte (1967–2011).

`🟢 Presente` · `🔴 Lacuna na fonte` · `⚪ Ano sem edição`

```text
1954–1967           | 🟢 01º(1954):14  🟢 02º(1959):21  🟢 03º(1961):31  🟢 04º(1963):51  🔴 05º(1967):—
1971–1982           | 🟢 06º(1971):41  🟢 07º(1973):79  🟢 08º(1975):28  🟢 09º(1977):91  🟢 10º(1979):109  🟢 11º(1982):44
1983–1997 (lacuna)  | 🔴 12º(1983):—  🔴 13º(1985):—  🔴 14º(1987):—  🔴 15º(1989):—  🔴 16º(1991):—  🔴 17º(1994):—  🔴 18º(1997):—
2000–2011 (lacuna)  | 🔴 19º(2000):—  🔴 20º(2002):—  🔴 21º(2005):—  🔴 22º(2007):—  🔴 23º(2009):—  🔴 24º(2011):—
2013–2026           | 🟢 25º(2013):435  🟢 26º(2015):417  🟢 27º(2017):359  🟢 28º(2019):785  🟢 29º(2022):183  🟢 30º(2024):369  🟢 31º(2026):328
```

<details>
<summary>Detalhamento das 31 edições (1954–2026)</summary>

| Edição | Ano | Sede | Situação | Fonte |
| :---: | :---: | :--- | :--- | :--- |
| 01º | 1954 | Recife – PE | 🟢 Digitalizado | [Omeka Coleção 7](http://repositorio.febab.org.br/collections/show/7) |
| 02º | 1959 | Salvador – BA | 🟢 Digitalizado | [Omeka Coleção 9](http://repositorio.febab.org.br/collections/show/9) |
| 03º | 1961 | Curitiba – PR | 🟢 Digitalizado | [Omeka Coleção 10](http://repositorio.febab.org.br/collections/show/10) |
| 04º | 1963 | Fortaleza – CE | 🟢 Digitalizado | [Omeka Coleção 11](http://repositorio.febab.org.br/collections/show/11) |
| 05º | 1967 | São Paulo – SP | 🔴 Lacuna | Impresso (bibliotecas depositárias) |
| 06º | 1971 | Belo Horizonte – MG | 🟢 Digitalizado | [Omeka Coleção 15](http://repositorio.febab.org.br/collections/show/15) |
| 07º | 1973 | Belém – PA | 🟢 Digitalizado | [Omeka Coleção 16](http://repositorio.febab.org.br/collections/show/16) |
| 08º | 1975 | Brasília – DF | 🟢 Digitalizado | [Omeka Coleção 17](http://repositorio.febab.org.br/collections/show/17) |
| 09º | 1977 | Porto Alegre – RS | 🟢 Digitalizado | [Omeka Coleção 18](http://repositorio.febab.org.br/collections/show/18) |
| 10º | 1979 | Curitiba – PR | 🟢 Digitalizado | [Omeka Coleção 20](http://repositorio.febab.org.br/collections/show/20) |
| 11º | 1982 | João Pessoa – PB | 🟢 Digitalizado | [Omeka Coleção 21](http://repositorio.febab.org.br/collections/show/21) |
| 12º–18º | 1983–1997 | Diversas | 🔴 Lacuna | Impresso (bibliotecas depositárias) |
| 19º–22º | 2000–2007 | Diversas | 🔴 Lacuna | CD-ROM / mídia física offline |
| 23º–24º | 2009–2011 | Bonito / Maceió | 🔴 Lacuna | Hotsite descontinuado (parcial na BRAPCI) |
| 25º | 2013 | Florianópolis – SC | 🟢 Digitalizado | [Omeka Coleção 8](http://repositorio.febab.org.br/collections/show/8) |
| 26º | 2015 | São Paulo – SP | 🟢 Digitalizado | [RBBD v.11](https://rbbd.febab.org.br/rbbd/issue/view/73) |
| 27º | 2017 | Fortaleza – CE | 🟢 Digitalizado | [RBBD v.13](https://rbbd.febab.org.br/rbbd/issue/view/80) |
| 28º | 2019 | Vitória – ES | 🟢 Digitalizado | [OJS FEBAB](https://portal.febab.org.br/cbbd2019/issue/current) |
| 29º | 2022 | Virtual | 🟢 Digitalizado | [OJS FEBAB](https://portal.febab.org.br/cbbd2022/issue/current) |
| 30º | 2024 | Recife – PE | 🟢 Digitalizado | [OJS FEBAB](https://portal.febab.org.br/cbbd2024/issue/current) |
| 31º | 2026 | Curitiba – PR | 🟢 Digitalizado | [OJS FEBAB](https://portal.febab.org.br/cbbd2026/issue/current) |

</details>

---

## Estrutura dos Dados

Arquivos prontos para uso em `data/`:
- `data/cbbd_articles.json` — Matriz completa conforme [`schemas/article.v1.schema.json`](schemas/article.v1.schema.json).
- `data/cbbd_articles.csv` — Tabela UTF-8 com BOM (compatível com Excel, R e pandas).
- `data/cbbd_articles.sqlite` — Banco SQLite3 com tabela `articles` e índice full-text `articles_fts`.

**Campos principais:** `id`, `doi`, `title`, `authors`, `year`, `abstract`, `keywords`, `url`, `pdf_url`, além de `event_name`, `edition`, `city`, `state`, `source_platform`.

---

## Uso Rápido

```python
import pandas as pd
df = pd.read_json("data/cbbd_articles.json")
print(len(df), df["year"].min(), df["year"].max())
```

```bash
sqlite3 data/cbbd_articles.sqlite "SELECT year, COUNT(*) FROM articles GROUP BY year ORDER BY year;"
```

---

## Notas e Limitações

- Das 31 edições históricas do CBBD, 14 edições (`05º` de 1967 e `12º ao 24º` de 1983–2011) existem apenas em anais impressos, CD-ROMs offline ou hotsites descontinuados, motivo da classificação como acervo fragmentado.
- Três registros de preâmbulo/anexos trazem o ano de publicação do volume no ano seguinte ao evento (`07º` em 1974, `26º` em 2016, `30º` em 2025); a tabela de cobertura agrupa por edição.
- Cobertura de resumos de `96,6%` (`114` trabalhos históricos sem resumo na origem). Depósito no Zenodo pendente.

---

## Citação e Licença

```bibtex
@misc{cbbd_open_database_2026,
  author       = {BRAN Org},
  title        = {CBBD Open Database},
  year         = {2026},
  publisher    = {BRAN Org},
  url          = {https://github.com/BRAN-Org/cbbd-open-database}
}
```

**ABNT:** BRAN ORG. **CBBD Open Database**. 2026. Disponível em: `<https://github.com/BRAN-Org/cbbd-open-database>`.

Dados sob [CC BY-NC-SA 4.0](LICENSE) (uso acadêmico e científico com atribuição); scripts em `scripts/` sob GPL-3.0.
