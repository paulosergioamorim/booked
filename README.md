# BookED

Rede social de leitores em linha de comando, escrita em C. O programa carrega livros e leitores de arquivos de texto, executa uma sequência de comandos e imprime o resultado na saída padrão.

## Compilação e execução

Requer `gcc` e `make`.

```bash
make
```

O binário `booked` lê `livros.txt`, `leitores.txt` e `comandos.txt` do **diretório atual**:

```bash
cd tests/test0
../../booked
```

## Formato das entradas

Os campos são separados por `;` e a primeira linha de cada arquivo é um cabeçalho.

| Arquivo | Campos |
|---|---|
| `livros.txt` | `id;titulo;autor;genero;ano` |
| `leitores.txt` | `id;nome;n_preferencias;preferencia_1;...;preferencia_n` |
| `comandos.txt` | `funcionalidade;id1;id2;id3` |

## Comandos

Campos não utilizados recebem `0`.

| Linha | Ação |
|---|---|
| `1;leitor;livro;0` | Marca o livro como lido |
| `2;leitor;livro;0` | Adiciona o livro aos desejados |
| `3;recomendador;livro;destinatario` | Recomenda um livro |
| `4;destinatario;livro;recomendador` | Aceita uma recomendação |
| `5;destinatario;livro;recomendador` | Rejeita uma recomendação |
| `6;leitor1;0;leitor2` | Lista os livros lidos em comum |
| `7;leitor1;0;leitor2` | Verifica se há afinidade, direta ou indireta |
| `8;0;0;0` | Imprime todos os leitores |

Dois leitores têm afinidade direta se compartilham ao menos uma preferência. A afinidade indireta corresponde à existência de um caminho entre eles no grafo de afinidades, verificada por busca em profundidade (DFS).

## Estrutura

| Módulo (`source/`) | Responsabilidade |
|---|---|
| `main.c` | Carga dos arquivos, laço principal e liberação de memória |
| `command` | Leitura e despacho dos comandos |
| `user` | Leitores, recomendações e afinidades |
| `book` | Livros |
| `recommendation` | Par (livro, recomendador) |
| `list`, `cell` | Lista encadeada genérica (`void *` e ponteiros para função) |
| `utils` | Abertura de arquivos e tipos de callback |

## Testes

Cada diretório em `tests/` contém as três entradas e a saída esperada (`saida.txt`). O script compila o projeto, compara as saídas e verifica a memória com Valgrind:

```bash
bash runTests.sh
```

Os resultados são gravados em `tests/<caso>/saidas/`.

## Autores

Paulo Sérgio Amorim e Vitor S. Passamani.
