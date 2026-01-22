# Sistema de Revisão e Estudo com Flashcards + Gamificação

## 1) Objetivo

Organizar o conteúdo em **flashcards estruturados** e aplicar regras simples de gamificação para incentivar consistência, revisão e progressão no estudo.

## 2) Modelo de Card

Todos os cards seguem o schema `cards/schema.json`. Campos principais:

- `id`: identificador único.
- `tema`: assunto central.
- `artigo`: referência legal (quando aplicável).
- `tipo`: ex.: `conceitual`, `caso_pratico`, `verdadeiro_falso`.
- `pergunta`: enunciado.
- `resposta_correta`: resposta objetiva.
- `explicacao`: justificativa/resumo.
- `nivel`: `facil`, `medio`, `dificil`.
- `tags`: palavras-chave para filtros.

## 3) Formato de armazenamento

- **JSONL**: cada linha é um card completo em JSON.
- Você pode ter vários arquivos em `cards/` (ex.: `lia.jsonl`, `constitucional.jsonl`).

## 4) Revisão (cadência sugerida)

Sugestão de intervalos por nível:

- **Fácil**: revisar em 5, 10, 20 dias.
- **Médio**: revisar em 3, 7, 14 dias.
- **Difícil**: revisar em 1, 3, 7 dias.

> Você pode ajustar esta regra de acordo com o seu ritmo.

## 5) Gamificação

As regras estão em `config/gamificacao.json`. Sugestão:

- **Pontos por acerto**: 10
- **Pontos por erro**: 2 (por tentativa)
- **Bônus por sequência (streak)**:
  - 3 dias: +15
  - 7 dias: +40
  - 14 dias: +100
- **Níveis**: definidos por faixas de pontos.
- **Badges**: metas por tema, quantidade de cards e consistência.

## 6) Como acompanhar progresso

Use o template `progress/progresso.template.json` para registrar:

- Pontuação total.
- Nível atual.
- Streak de dias.
- Histórico de revisões.
- Estatísticas por tema.

## 7) Exemplo de fluxo diário

1. Selecione 15–30 cards por tema.
2. Responda e registre acertos/erros.
3. Atualize pontuação e streak.
4. Reforce os cards errados no final do dia.

