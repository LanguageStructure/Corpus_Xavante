# Changelog

## [Não lançado]

### Adicionado
- *Uburé Rowatsu'u 'Manharĩ* (Projeto Tucum – Polo II, coord. Georg Lachnitt, 1997; fonte AX-0051): 80 textos de professores xavante, transcritos visualmente página a página com preservação dos diacríticos do impresso (ĩ, ẽ, ö, õ etc.).
  - `texts/ubure_rowatsuu_manhari_1997/transcricao.md`: transcrição diplomática, com as quebras de linha e a paginação impressa.
  - `texts/ubure_rowatsuu_manhari_1997/segmentos.tsv` e `indice.json`: 1.637 segmentos por frase e índice de textos e autores.
  - `docs/leitura/ubure_rowatsuu_manhari_1997.json`: os mesmos segmentos no leitor público e nas estatísticas.
- Entrada correspondente em `metadata/rowatsuu-catalog.json`.

### Corrigido
- *Uburé Rowatsu'u 'Manharĩ*: revisão de diacríticos após conferência com o OCR do AX-0051. *Ane* → *Ãne* (texto 52); *tsiwi ẽ/ẽré* → *tsiwi é/éré*, como no impresso e no texto 54 (texto 75); *niwi/niwimhã* → *niwĩ/niwĩmhã* (texto 19); *paho* → *pahö* (texto 66); nome do autor do texto 53 → *Tserewaibẽ*; *Rowatu'u'wa* → *Rowatsu'u'wa* (texto 49). Aplicado à transcrição, aos segmentos, ao índice e aos dados do leitor.

### Estado dos dados
Transcrição não revisada por falante; segmentação automática por frase; sem tradução. Leituras incertas marcadas com `[?]`, trechos ilegíveis no impresso com `[…]`.

## [0.2.0] — 2026-10-18 (preparação)

### Adicionado
- Sete narrativas tradicionais xavante, organizadas em 1.007 unidades textuais preliminares, com glosas portuguesas de trabalho.
- Leitura contínua das narrativas e consulta lexical por palavra e por ocorrências.
- Fluxo local de edição paralela xavante–português, com salvamento e cópias de segurança.
- Rascunhos de anotação CoNLL-U e alinhamentos TSV para revisão.

### Alterado
- Normalização inicial de `ò` para `o` e `è` para `e` nos textos xavante das narrativas.
- Separação entre transcrição original, texto normalizado, glosa e anotação linguística.

### Estado dos dados
As 1.007 unidades são segmentos preliminares, não necessariamente sentenças. Glosas e alinhamentos exigem revisão; os rascunhos CoNLL-U não constituem anotação morfossintática validada. As melhorias de editor e leitor foram testadas localmente e precisam ser incorporadas ao repositório antes da criação da tag v0.2.0.

## [0.1.0] — 2026-10-08
- Estrutura inicial do Corpus Xavante, metadados e fluxo de edição.
