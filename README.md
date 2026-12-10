# Técnicas de Programação

Repositório de estudos e exercícios práticos relacionados às disciplinas de **Técnicas de Programação 1 e 2**. O conteúdo é organizado principalmente por curso, módulo e assunto, reunindo exemplos de Python, desafios de lógica, avaliações e certificados.

## Objetivo

Registrar o progresso do aprendizado de programação e manter, em um só lugar, exercícios e implementações desenvolvidos durante os estudos. O repositório tem caráter didático: seus arquivos são, em sua maioria, programas independentes, e não partes de uma aplicação única.

## Stack Tecnológica

| Categoria | Tecnologia | Uso observado |
|---|---|---|
| Linguagem | Python | Linguagem dos exercícios e exemplos identificados no repositório. |
| Biblioteca padrão | `math` | Utilizada no cálculo de raízes de uma equação do segundo grau. |
| Biblioteca padrão | `json` | Utilizada em um exemplo de leitura de dados JSON. |
| Formato de dados | JSON | Arquivo de exemplo usado no conteúdo sobre arquivos. |
| Controle de versão | Git / GitHub | Repositório hospedado no GitHub; `.gitattributes` habilita a normalização de finais de linha para arquivos de texto. |
| Licença | MIT | Licença registrada no arquivo `LICENSE`. |

Não foram identificados frameworks, dependências externas, banco de dados ou ferramentas de automação de testes e CI/CD.

## Estrutura do Projeto

A árvore abaixo destaca os diretórios e arquivos representativos. Os diretórios de exercícios contêm mais exemplos do que os exibidos aqui.

```text
.
├── .gitattributes
├── LICENSE
├── README.md
└── tecnicas_de_programacao_1
    ├── Certificados
    │   ├── Certificado_PythonEssencial2.pdf
    │   └── Fundamentod-Python1-ArthurResende.pdf
    ├── Conhecimento
    │   ├── Python_essencial1
    │   │   ├── Modulo-1 Introducao
    │   │   ├── Modulo 2-Tipos de dados
    │   │   │   ├── Interacao_usuario
    │   │   │   ├── Print_end_sep
    │   │   │   ├── literais
    │   │   │   ├── operadores
    │   │   │   └── variaveis
    │   │   ├── Modulo 3
    │   │   │   ├── Decisao
    │   │   │   ├── Listas
    │   │   │   └── loop
    │   │   ├── Modulo 4 - Funções
    │   │   │   └── prova_seccao
    │   │   ├── Projeto_Final
    │   │   └── TesteFinal
    │   └── Python_essencial2
    │       ├── Modulo_1
    │       │   └── Modulos
    │       ├── Modulo 2
    │       │   ├── strings
    │       │   └── try_execpt
    │       ├── Modulo 3
    │       │   └── POO
    │       ├── Modulo4
    │       │   ├── Calendar
    │       │   ├── Datetime
    │       │   ├── Geradores_iteradores
    │       │   ├── Interacao_SO
    │       │   ├── arquivos
    │       │   ├── closures
    │       │   └── lambda_filter_map
    │       └── Prova_final
    └── Desafios_por_fora
        ├── calcular_media.py
        ├── equacao.py
        ├── numero_em_letra.py
        └── piramide_de_asterisco.py
```

### Raiz do repositório

- **`.gitattributes`**: configura a detecção de arquivos de texto e a normalização de finais de linha para LF.
- **`LICENSE`**: contém os termos da licença MIT.
- **`README.md`**: arquivo de apresentação do projeto.
- **`tecnicas_de_programacao_1/`**: reúne materiais e exercícios associados ao primeiro conjunto de estudos da disciplina.

### `tecnicas_de_programacao_1/Certificados`

Armazena dois certificados em PDF relacionados a cursos de Python: `Fundamentod-Python1-ArthurResende.pdf` e `Certificado_PythonEssencial2.pdf`. São documentos de referência e comprovação de formação, não módulos executados pelo projeto.

### `tecnicas_de_programacao_1/Conhecimento/Python_essencial1`

Organiza exercícios introdutórios por módulos e assuntos:

- **`Modulo-1 Introducao/`**: contém exemplos iniciais, como `primeiro_programa.py`, além de arquivos sobre literais e operadores.
- **`Modulo 2-Tipos de dados/`**: agrupa exercícios de interação com o usuário, impressão formatada, variáveis, literais e operadores aritméticos. A separação por assunto permite acompanhar conceitos básicos da linguagem em exemplos pequenos.
- **`Modulo 3/`**: reúne exemplos de estruturas de decisão, listas e laços de repetição.
- **`Modulo 4 - Funções/`**: concentra exercícios de funções, manipulação de listas e dicionários, além de uma subpasta de exercícios de avaliação.
- **`Projeto_Final/`**: contém `jogo_da_velha.py`, uma implementação procedural e interativa de jogo da velha.
- **`TesteFinal/`**: agrupa exercícios identificados por numeração (`ex001.py` a `ex024.py`), organizados como atividades de avaliação.

### `tecnicas_de_programacao_1/Conhecimento/Python_essencial2`

Continua os estudos com tópicos de linguagem, estruturas de dados e recursos da biblioteca padrão:

- **`Modulo_1/Modulos/`**: apresenta exemplos de importação e uso de módulos. Há subpastas para módulos e pacotes e exemplos envolvendo módulos selecionados.
- **`Modulo 2/strings/`**: reúne exercícios de manipulação e comparação de strings, incluindo exemplos relacionados a anagramas e palíndromos. A pasta `try_execpt/` contém um exercício sobre tratamento de exceções.
- **`Modulo 3/POO/`**: contém exemplos de programação orientada a objetos. Entre eles estão `fila.py` e `pilha.py`, que modelam estruturas de dados com classes, e arquivos sobre herança, polimorfismo e avaliação.
- **`Modulo4/`**: reúne exemplos de geradores e iteradores, closures, expressões `lambda`, `filter` e `map`, interação com o sistema operacional, datas e calendário.
- **`Modulo4/arquivos/`**: contém `lendo.py`, `exemplo.json` e `file.txt`, usados nos exemplos de leitura de arquivos e dados JSON.
- **`Prova_final/`**: reúne `arq01.py` e `mod.py`, arquivos associados à avaliação final.

O inventário também encontrou diretórios `__pycache__` e arquivos `.pyc` dentro do conteúdo de módulos. Eles são artefatos compilados pelo Python e não constituem implementações principais do projeto.

### `tecnicas_de_programacao_1/Desafios_por_fora`

Agrupa exercícios adicionais, separados da sequência de módulos:

- **`calcular_media.py`**: percorre um dicionário de pessoas e listas de notas, calcula a média e exibe uma classificação com base no limite definido no código.
- **`equacao.py`**: separa o cálculo do discriminante (`delta`) e das raízes em funções; solicita os coeficientes pelo terminal e avalia a expressão para as raízes calculadas.
- **`numero_em_letra.py`**: transforma uma quantidade de 1 a 26 em uma lista de letras do alfabeto e informa quando o valor está fora do intervalo.
- **`piramide_de_asterisco.py`**: lê um valor e imprime linhas de asteriscos de tamanho crescente.

## Principais Implementações

### Exercícios progressivos de Python

Os diretórios `Python_essencial1` e `Python_essencial2` apresentam exercícios separados por módulo e assunto. Essa organização permite estudar conceitos isoladamente e acompanhar a passagem de fundamentos — como variáveis, operadores e entrada de dados — para listas, funções, strings, módulos e outros recursos da linguagem.

Os arquivos são scripts didáticos independentes. Não há evidência de que formem um pacote de aplicação integrado ou compartilhem um ponto de entrada central.

### Jogo da velha

**Arquivo:** `tecnicas_de_programacao_1/Conhecimento/Python_essencial1/Projeto_Final/jogo_da_velha.py`

O jogo representa o tabuleiro como uma matriz 3 × 3: valores `0`, `1` e `-1` indicam, respectivamente, uma casa vazia e as marcas dos dois jogadores. A função `game()` alterna os jogadores, solicita linha e coluna pelo terminal e registra a jogada quando a posição está livre. A função `ganhou()` verifica linhas, colunas e diagonais; `exibe()` imprime o tabuleiro; e `menu()` permite iniciar novas partidas ou sair.

A implementação demonstra decomposição procedural em funções, uso de listas aninhadas, repetição, condicionais e interação textual. O código consultado não apresenta uma verificação explícita para todas as entradas possíveis de coordenadas nem uma condição de encerramento para empate.

### Estruturas de dados com classes

**Arquivos:** `tecnicas_de_programacao_1/Conhecimento/Python_essencial2/Modulo 3/POO/fila.py` e `pilha.py`

- Em **`fila.py`**, a classe `Queue` mantém elementos em uma lista e um contador. `put()` adiciona elementos e `get()` remove um elemento da fila; `verifica_vazia()` informa se ela está vazia.
- Em **`pilha.py`**, a classe `Stack` implementa operações de inserção e remoção no topo. `CountingStack` herda de `Stack` e atualiza um contador nas operações de inclusão e remoção.

Esses exemplos relacionam classes, estado interno, métodos e estruturas de dados. A fila segue a lógica FIFO (primeiro a entrar, primeiro a sair) e a pilha, LIFO (último a entrar, primeiro a sair). São implementações para estudo; não há indicação de que sejam utilizadas por uma aplicação maior.

### Resolução de equação do segundo grau

**Arquivo:** `tecnicas_de_programacao_1/Desafios_por_fora/equacao.py`

A função `delta()` calcula o discriminante. `valor_x()` usa esse resultado e `math.sqrt()` para obter as duas raízes reais. `calcula()` lê os coeficientes pelo terminal, chama as funções de cálculo e substitui as raízes na expressão para exibir os resultados.

O exemplo demonstra divisão de uma tarefa em funções, parâmetros, retorno de tupla, entrada textual e uso de uma biblioteca da linguagem. O código não trata explicitamente casos em que `a` é zero ou o discriminante é negativo.

### Cálculo de médias e conversão de números em letras

**Arquivos:** `calcular_media.py` e `numero_em_letra.py`, dentro de `Desafios_por_fora/`

O exercício de médias percorre um dicionário cujos valores são listas de notas e imprime a média e o resultado conforme a regra implementada. O exercício de conversão usa um intervalo validado por condição e as funções `ord()` e `chr()` para construir as letras correspondentes.

Ambos praticam coleções, iteração, operações aritméticas, condições e apresentação de resultados. No caso da média, a coleção de dados usada no exemplo está definida diretamente no script.

## Conhecimentos Técnicos Aplicados

### Python e fundamentos de programação

Os exercícios evidenciam uso de variáveis, tipos básicos, operadores, entrada e saída pelo terminal, condicionais e laços. Esses fundamentos permitem representar dados, controlar o fluxo dos programas e resolver problemas pequenos de forma sequencial e verificável.

### Coleções e manipulação de dados

Listas, listas aninhadas e dicionários aparecem nos exercícios de módulos, no tabuleiro do jogo, na fila, na pilha e no cálculo de médias. Essas estruturas permitem agrupar valores e processá-los com operações e iterações adequadas ao formato dos dados.

### Funções e decomposição procedural

Funções como `delta()`, `valor_x()`, `calcula()`, `ganhou()` e `exibe()` dividem algumas soluções em etapas com responsabilidades identificáveis. Essa decomposição facilita acompanhar o fluxo e reutilizar uma operação dentro do mesmo exercício.

### Programação Orientada a Objetos

As classes `Queue`, `Stack` e `CountingStack` demonstram criação de objetos, atributos, métodos e estado interno. `CountingStack` também evidencia herança e redefinição de métodos para complementar o comportamento da classe-base.

### Algoritmos e lógica

Os exemplos trabalham com cálculo de médias, resolução de equações, mapeamento de números para letras, construção de padrões com laços e verificação de combinações vencedoras em um tabuleiro. São soluções de escopo didático, adequadas para praticar decomposição de problemas e estruturas de controle.

### Biblioteca padrão e arquivos

O código consultado utiliza `math` para a raiz quadrada e `json` para carregar dados de um arquivo. A pasta `Modulo4/arquivos/` também contém arquivos de dados usados nos exemplos. Isso demonstra o uso de recursos disponíveis na própria instalação do Python, sem evidência de dependências externas necessárias.

### Versionamento e colaboração

O projeto está hospedado no GitHub e inclui `.gitattributes` para normalização de arquivos de texto e `LICENSE` com a licença MIT. A presença desses arquivos documenta aspectos básicos de manutenção e distribuição do repositório.

## Arquitetura e funcionamento

O repositório é organizado como uma coleção didática de scripts Python, agrupados por curso, módulo e assunto. Cada arquivo pode ser executado individualmente quando contém um fluxo de execução próprio; não foi identificado um comando central que inicialize uma aplicação integrada.

Alguns scripts executam operações diretamente no nível principal do arquivo — por exemplo, solicitam dados, imprimem resultados ou chamam uma função ao serem iniciados. Por isso, execute cada exercício separadamente em vez de importar todos os arquivos como se fossem módulos de uma única aplicação.

## Como Executar o Projeto

### Pré-requisitos

- Python 3 instalado e disponível no terminal.
- Git, caso queira clonar o repositório.

Não foi encontrado arquivo de dependências, como `requirements.txt` ou `pyproject.toml`. Os exemplos consultados utilizam recursos da biblioteca padrão do Python, mas não foi possível confirmar uma versão mínima de Python aplicável a todos os arquivos.

### Obter o código

```bash
git clone https://github.com/arthurresendes/Tecnicas_programacao.git
cd Tecnicas_programacao
```

### Executar um exercício

Execute o arquivo desejado com o interpretador Python 3. Por exemplo:

```bash
python3 "tecnicas_de_programacao_1/Desafios_por_fora/piramide_de_asterisco.py"
```

Em ambientes Windows, o comando pode ser:

```powershell
py -3 "tecnicas_de_programacao_1/Desafios_por_fora/piramide_de_asterisco.py"
```

Outros exercícios interativos podem solicitar valores no terminal. Para executar outro exemplo, substitua o caminho pelo arquivo `.py` correspondente.

## Considerações finais

Este repositório documenta uma trajetória de aprendizado em Python por meio de exemplos curtos, desafios e exercícios organizados por assunto. Seus pontos mais representativos são o estudo progressivo dos fundamentos da linguagem, a prática de algoritmos e a introdução a classes e estruturas de dados.
