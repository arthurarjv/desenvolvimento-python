# Desenvolvimento em Python

Exercícios da disciplina de Desenvolvimento em Python, um arquivo por semana. Cada arquivo roda sozinho com Python 3.10 ou mais recente (a Semana 02 usa `match/case`).

## O que tem em cada semana

### Semana 01: `entregavel_semana01.py`
Seis exercícios com `input()` e `print()`: troco, média de três notas, conversão de segundos para HH:MM:SS, desconto em porcentagem, par ou ímpar e nome invertido.

### Semana 02: `entregavel_semana02.py`
Condicionais e laços:
- Classificação de cliente (Bronze, Prata, Ouro ou Diamante) por idade e renda, com `if/elif/else`.
- Calculadora de quatro operações com `match/case`.
- Leitura de cinco números com `for`, mostrando soma, média, maior e menor.
- Senha com até três tentativas usando `while`.

### Semana 03: `entregavel_semana03.py`
Funções com parâmetros e retorno:
- Calculadora que devolve `None` na divisão por zero.
- Conversão de Celsius para Fahrenheit e validação de senha (8 caracteres, com letra e número).
- `*args` para somar preços e `**kwargs` para montar a ficha de um aluno.
- Cópia da lista antes de adicionar um item, para não alterar a original.
- Média, mediana e moda, fatorial recursivo e um relatório de texto configurável.
- Trechos em Portugol nos comentários.

### Semana 04: `entregavel_semana04.py`
Cadastro de produtos (nome, preço e categoria) digitado pelo usuário e guardado em uma lista de dicionários:
- Filtra os produtos abaixo e acima de um valor de referência.
- Ordena por preço com `sort()` e `sorted()`.
- Lista as categorias sem repetição com `set()`.
- Calcula o menor preço, o maior e a média, e guarda o resultado em uma tupla.

Cada parte tem a versão equivalente em Portugol nos comentários, incluindo um Bubble Sort.

### Semana 05: `entregavel_semana05.py`
Lê um arquivo CSV de clientes (`dados_clientes.csv`) e confere o formato de e-mail, CPF, telefone e data com expressões regulares (`re`). Se o arquivo não existir, o programa cria um de exemplo com seis clientes. No fim, mostra quantos registros passaram, quantos falharam e o motivo de cada falha.
- Usa `try/except/else/finally` e uma exceção própria, `FormatoInvalidoError`.
- A verificação do CPF olha só o formato (000.000.000-00), não os dígitos verificadores.

### Semana 06: `entregavel_semana06.py`
Sistema de produtos com classes:
- `Produto` é uma classe abstrata (`ABC`). `ProdutoFisico` e `ProdutoDigital` herdam dela, e `ProdutoPerecivel` herda de `ProdutoFisico`.
- Cada tipo calcula o preço final de um jeito: o físico soma o frete, o digital tem 10% de desconto e o perecível soma o frete e tem 5% de desconto.
- Os atributos usam `@property` e recusam valores inválidos, como preço ou estoque negativos.
- `__str__`, `__repr__` e `__lt__` servem para exibir e ordenar os produtos.

## Como executar

```bash
python entregavel_semana01.py
```

Troque o número pelo da semana. As semanas 01, 02 e 04 pedem dados no terminal. As semanas 03, 05 e 06 rodam com exemplos prontos. A Semana 05 cria o `dados_clientes.csv` na pasta em que for executada.
