# Declaração de uso de IA generativa

Conforme a Portaria CNPq nº 2.664/2026, declaramos que **houve uso** de IA generativa neste projeto.

## Ferramenta
- Nome: Claude (Anthropic)
- Modelo/versão: Claude Sonnet 5.5 (itens a, b e c) e Claude Opus 5.5 (itens d e e)

## Etapas e finalidade

| Etapa | Finalidade específica do uso |
|-------|------------------------------|
| Estrutura do repositório | Geração do esqueleto inicial de pastas e arquivos |
| Item (a): alfabeto e tokens | Explicação dos conceitos de lexema, classe e valor; revisão da tabela feita pelo grupo |
| Item (a): gramática EBNF | Rascunho das regras de expressão; revisão e correção da EBNF escrita pelo grupo |
| Item (a): precedência e exemplos | Redação da tabela de precedência e dos 5 exemplos justificados, conferidos pelo grupo |
| Revisão teórica | Explicação de conceitos da disciplina (derivação, ambiguidade, AST) |
| Item (b): lexer | Explicação de expressões regulares e autômatos; geração do `lexer.py` e da tabela de transições, conferidos e testados pelo grupo |
| Item (b): testes do lexer | Geração dos testes válidos e inválidos, executados pelo grupo (21 passando) |
| Item (c): parser | Geração do `parser.py` (descendente recursivo, uma função por regra da EBNF) e dos testes válidos e inválidos do parser, conferidos e testados pelo grupo |
| Item (d): AST | Inclusão do campo `linha` nos nós, preenchimento no parser e geração de `tests/validos/test_ast.py`, conferidos e testados pelo grupo |
| Item (e): interpretador | Geração do `interpreter.py` (tabela de símbolos, verificações de tipo, limite de iterações) e dos testes válidos e inválidos, conferidos e testados pelo grupo |
| Relatório (rascunho) | Rascunho da seção de análise léxica e dos exemplos de acertos e falhas da IA, revisados pelo grupo |
| Falha corrigida | A IA afirmou que `1x` seria erro léxico automaticamente; descartamos a premissa e acrescentamos uma regra explícita no lexer, registrada no diário (16/11 e 18/11) |

Todo código e artefato gerado foi revisado, testado e é explicado pelos integrantes.
O acompanhamento detalhado está em `docs/diario_de_bordo.md`.

