# Python:

## Variáveis

Containers para valores (**string**, **integer**, **float**, **boolean**), python sabe sozinho, mas é possível converter:

- **str( )**
- **int( )**
- **float( )**
- **bool( )**

## Funções para receber e exibir dados

#### input( )

É possível já receber o dado formatado, exemplo:

```num = int(input("Insira um numero: "))```

#### print( )

Para exibir já formatado, f + variável entre chaves { }:

```print(f"O numero inserido eh: {num}")```

## Matemática

#### Funções

- Arredondamento (valor, quantidade de casas):
**round( )**
- Absoluto (valor):
**abs( )**
- Potência (valor, expoente):
**pow( )**
- Máximo (valor1, valor2, ...):
**max( )**
- Mínimo (valor1, valor2, ...):
**min( )**

#### Operadores e Atribuição composta

( **+** ) ( **-** ) ( * ) ( **/** ) ( **%** )

- Soma: +=
- Subtração: -=
- Multiplicação: *=
- Divisão: /=
- Potencia: **=

## Condicionais

**if** condição **:**
**elif** condição 1 **:**
**elif** condição n **:**
**else:**

#### Operador ternário

X **if** *condição* **else** Y

```print("Positivo" if num > 0 else "Negativo")```

#### Operadores lógicos

**not**, **and**, **or**.

## Strings

#### Funções

- Tamanho do texto:
**len( )**
- Encontrar posição do primeiro caracter:
**string.find( )**
- Encontrar posição do último caracter (retorna **-1** caso não encontre):
**string.rfind( )**
- Contar quantidade do mesmo caracter:
**string.count( )**
- Mudar primeira letra para maiúscula:
**string.capitalize( )**
- Mudar todas as letras para maiúsculas:
**string.upper( )**
- Mudar todas as letras para minúsculas:
**string.lower( )**
- Boolean que verifica se todos os caracteres são números:
**string.isdigit( )**
- Boolean que verifica se todos os caracteres são letras (falso se conter espaços):
**string.isalpha( )**
- Troca qualquer caracter por outro (caracter a ser substituído, substituto):
**string.replace( )**