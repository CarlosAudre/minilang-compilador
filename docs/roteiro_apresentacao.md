# Roteiro de falas do vídeo de apresentação

> Cada fala tem cerca de 40 a 60 segundos (100 a 150 palavras). Os trechos em *itálico entre colchetes* são o que mostrar na tela.
> Divisão sugerida: quem fala em cada letra é decisão do grupo (Paulo Gustavo, Carlos Audre, Raphael Uchoa). Todos os comandos abaixo funcionam na raiz do repositório.

## Abertura

"Olá, somos Paulo Gustavo, Carlos Audre e Raphael Uchoa, e vamos apresentar a MiniLang, uma linguagem pequena com compilador-interpretador feito em Python para a disciplina de Linguagens Formais e Compiladores da UNIT. O projeto tem quatro partes em sequência: o lexer, o parser, a AST e o interpretador. Vamos passar pelos itens de a até g e, no fim, responder à pergunta de pesquisa sobre o uso de IA generativa, que neste projeto foi o Claude, da Anthropic."

*[Mostrar o README e a estrutura de pastas: `src/`, `tests/`, `exemplos/`, `docs/`.]*

## Letra (a): alfabeto, gramática e exemplos

"No item (a) definimos a linguagem. O alfabeto tem 25 classes de token: números e identificadores, que guardam o lexema, as palavras reservadas `true`, `false`, `while`, `for`, `if`, `else` e `print`, os operadores aritméticos e de comparação, a atribuição, parênteses, chaves e ponto e vírgula.

A gramática está em EBNF, com 13 regras. A precedência vem da hierarquia das regras: `comparacao`, `aritmetica`, `termo` e `fator`. Quanto mais fundo o nível, mais cedo a operação é resolvida. Por isso, em `10 + 5 * 2`, o produto é calculado primeiro. Soma e multiplicação associam à esquerda, e a comparação usa colchetes, então `a < b < c` é rejeitado.

Escrevemos cinco exemplos: um válido e quatro inválidos, um léxico, dois sintáticos e um semântico."

*[Mostrar `docs/gramatica.md`: a tabela de tokens, a EBNF e a tabela de precedência.]*

## Letra (b): análise léxica

"No item (b) construímos o lexer. Cada token tem uma expressão regular, e o conjunto vira um autômato finito determinístico com estados de q0 a q14, escrito à mão na função `tokenizar`.

Duas decisões importantes. Primeiro, a regra da leitura mais longa: `<=` vence `<`, e `==` vence `=`. Segundo, palavras reservadas são reconhecidas como identificadores e depois consultadas numa lista, então `for` é palavra reservada e `forx` é identificador.

O lexer rejeita quatro situações, sempre com linha e coluna: um caractere fora do alfabeto, como o arroba; um número seguido de letra, como `1x`; um `!` sem o `=`; e um comentário de bloco que não fecha. Foi aqui que a IA errou pela primeira vez, ao afirmar que o `1x` seria rejeitado automaticamente."

*[Rodar `python -m src.lexer exemplos/programa_valido.ml` e mostrar a tabela de transições em `docs/gramatica.md`.]*

## Letra (c): análise sintática

"No item (c) fizemos o parser descendente recursivo preditivo, LL(1). Existe uma função para cada regra da EBNF, com o mesmo nome, e o parser só precisa olhar um token à frente.

Isso funciona porque a gramática não tem recursão à esquerda, já que as repetições com chaves viram laços `while`, e porque os First dos comandos são disjuntos. Também não existe o problema do `else` pendente, pois `if`, `while` e `for` exigem bloco com chaves.

A precedência aparece na própria chamada das funções. Em `1 + 2 * 3` a raiz da árvore é a soma, e em `(1 + 2) * 3` a raiz é a multiplicação. Comparamos com o SLR(1): ele aceitaria a gramática, mas exigiria tabelas LR sem nenhum ganho para uma gramática tão pequena."

*[Rodar `python -m src.parser exemplos/programa_valido.ml` e mostrar a árvore do `for`.]*

## Letra (d): AST

"No item (d) definimos a árvore sintática abstrata. Ela tem onze tipos de nó: número, booleano, variável, operação binária, atribuição, print, bloco, if, while, for e programa. Todos guardam a linha, o que permite as mensagens de erro do interpretador.

A diferença para a árvore concreta é que a AST descarta o que só servia para a análise: as cadeias de regras de filho único, os parênteses, o ponto e vírgula e as chaves. A precedência agora está na forma da árvore. Mantemos valores, nomes, operadores, a ordem dos operandos e as três cláusulas do `for`. A AST preserva exatamente o significado do programa. Temos 15 testes só para ela."

*[Mostrar `src/ast_nodes.py` e a saída do parser para um `while`.]*

## Letra (e): interpretador e tabela de símbolos

"No item (e) o interpretador percorre a AST. Os tipos são `int` e `bool`, sem conversão implícita, então `1 + true` é erro.

A tabela de símbolos é um dicionário de nome para símbolo, com tipo, valor e linha da definição. Inserção e busca custam O(1) em média, e um único escopo basta porque a linguagem não tem funções. O tipo é fixado na primeira atribuição.

Um detalhe: em Python, `bool` é subclasse de `int`, então usamos `type(valor) is bool` para a MiniLang seguir as próprias regras. A divisão é inteira truncada em direção a zero, como em C, e dividir por zero é erro semântico. O `for` equivale a uma inicialização seguida de um `while`. Cada laço tem limite de 100 mil iterações."

*[Rodar `python -m src.interpreter exemplos/programa_valido.ml` e mostrar a saída.]*

## Letra (f): catálogo de erros

"No item (f) catalogamos os erros em três categorias, cada uma com a sua exceção. O léxico informa linha e coluna: caractere inválido, número seguido de letra, comentário não fechado e `!` sozinho. O sintático também informa linha e coluna, como `esperado ';', encontrado ')'` num `for` sem atualização. O semântico informa a linha: condição que não é booleana, variável não definida, divisão por zero e tipo incompatível.

Escolhemos parar no primeiro erro. Os motivos são que erros em cascata confundem o aluno iniciante, que a posição do primeiro erro é precisa em uma gramática LL(1), que as fases já recebem entrada válida da anterior, e que o modo pânico custa mais e não foi pedido. A limitação é que a verificação semântica é dinâmica."

*[Rodar três arquivos de `exemplos/erros/`, um de cada categoria, por exemplo `lexico_2_numero_seguido_de_letra.ml`, `sintatico_1_for_sem_atualizacao.ml` e `semantico_3_divisao_por_zero.ml`.]*

## Letra (g): suíte de testes

"No item (g) temos 169 testes, todos passando, divididos em testes válidos e inválidos. Para `while` e `for` cobrimos os cinco casos pedidos: o laço que não executa porque a condição já começa falsa, o que executa uma vez, o que executa N vezes, o caso em que a atualização altera a variável de controle e o laço infinito.

O laço infinito é interrompido por um limite de iterações. Testamos as bordas: um laço com exatamente o número de voltas do limite passa, e a volta seguinte estoura. O contador é por laço, e a saída que veio antes do erro é mantida. Nos testes o limite é pequeno, então a suíte inteira roda em cerca de um segundo e meio."

*[Rodar `pytest` e mostrar `169 passed`.]*

## Pergunta de pesquisa e encerramento

"A pergunta era em que etapas a IA ajudou mais e onde errou. Ela foi mais útil nas tarefas mecânicas e bem especificadas: traduzir a EBNF em funções do parser, gerar testes e redigir justificativas. Errou na premissa, não no código. Disse que `1x` seria erro léxico sem regra explícita, misturou o escopo de dois itens e não considerou que `bool` é subclasse de `int` em Python. Por isso todo trecho gerado foi executado, testado e registrado no diário de bordo.

Esse foi o nosso projeto. Obrigado pela atenção."

*[Mostrar `declaracao_IA.md` e `docs/diario_de_bordo.md`.]*
