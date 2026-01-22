# Cards

## Formato

- Arquivos em **JSONL** (um JSON por linha).
- Cada linha representa um único card conforme `schema.json`.

## Exemplo (1 linha = 1 card)

```json
{"id":"LIA-ART3-001","tema":"Lei de Improbidade Administrativa","artigo":"Art. 3º","tipo":"caso_pratico","pergunta":"Um particular induz dolosamente um servidor a praticar ato de improbidade. Ele pode responder pela Lei 8.429/92?","resposta_correta":"Sim, se tiver induzido ou concorrido dolosamente para a prática do ato.","explicacao":"O art. 3º estende a aplicação da lei a terceiros que, mesmo não sendo agentes públicos, induzam ou concorram dolosamente para o ilícito.","nivel":"dificil","tags":["terceiro","sujeito_ativo","concurso_de_pessoas"]}
```

## Sugestão de convenção de IDs

- `<SIGLA-TEMA>-<ARTIGO>-<NUMERO>`
- Ex.: `LIA-ART3-001`

