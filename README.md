# Sistema de Revisão e Estudo com Flashcards + Gamificação

Este repositório define um **sistema simples e extensível** para revisão de conteúdos usando flashcards, com regras de gamificação e estruturas prontas para adicionar novos cards rapidamente.

## Estrutura

```
.
├── README.md
├── docs/
│   └── sistema.md
├── cards/
│   ├── schema.json
│   ├── README.md
│   └── lia.jsonl
├── config/
│   └── gamificacao.json
└── progress/
    └── progresso.template.json
```

## Como adicionar novos cards

1. Abra `cards/lia.jsonl` (ou crie um novo arquivo `cards/<tema>.jsonl`).
2. Adicione **um JSON por linha** seguindo o `cards/schema.json`.
3. Mantenha os IDs únicos (ex.: `LIA-ART3-001`, `LIA-ART4-002`).

Exemplo de card (igual ao exemplo fornecido):

```json
{
  "id": "LIA-ART3-001",
  "tema": "Lei de Improbidade Administrativa",
  "artigo": "Art. 3º",
  "tipo": "caso_pratico",
  "pergunta": "Um particular induz dolosamente um servidor a praticar ato de improbidade. Ele pode responder pela Lei 8.429/92?",
  "resposta_correta": "Sim, se tiver induzido ou concorrido dolosamente para a prática do ato.",
  "explicacao": "O art. 3º estende a aplicação da lei a terceiros que, mesmo não sendo agentes públicos, induzam ou concorram dolosamente para o ilícito.",
  "nivel": "dificil",
  "tags": ["terceiro", "sujeito_ativo", "concurso_de_pessoas"]
}
```

## Como funciona a gamificação

As regras detalhadas estão em `docs/sistema.md` e o arquivo `config/gamificacao.json` permite ajustar pontos, níveis e recompensas sem alterar os cards.

## Próximos passos (opcionais)

- Criar scripts para importar/exportar os cards.
- Conectar com apps de estudo (ex.: Anki) ou interfaces web.

