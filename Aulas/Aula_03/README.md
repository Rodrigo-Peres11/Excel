# Aula 03 — Funções de Texto, Datas e Tratamento de Erros

## Objetivo

Manipular informações textuais, calcular intervalos entre datas e tratar situações em que uma busca não encontra correspondência.

## Conteúdos estudados

- **ESQUERDA e DIREITA:** extração de caracteres do início ou do final de um texto.
- **EXT.TEXTO:** extração de caracteres a partir de uma posição específica.
- **ARRUMAR:** remoção de espaços excedentes entre palavras e nas extremidades.
- **CONCAT:** combinação de textos.
- **HOJE:** retorno da data atual.
- **DIAS:** cálculo da diferença entre duas datas.
- **TEXTO:** conversão de valores em texto com formatação definida.
- **SEERRO:** retorno de uma alternativa quando uma fórmula resulta em erro.

## Exercícios e resoluções

### Exercício 01 — Extrair o prefixo do código do pedido

```excel
=ESQUERDA([@[Código Pedido]];3)
```

### Exercício 02 — Extrair o sufixo do código do pedido

```excel
=DIREITA([@[Código Pedido]];4)
```

### Exercício 03 — Remover espaços excedentes do nome do cliente

```excel
=ARRUMAR([@[Cliente (Original)]])
```

### Exercício 04 — Combinar cliente e cidade

```excel
=CONCAT([@[Cliente Tratado]];" - ";[@Cidade])
```

### Exercício 05 — Calcular dias entre o pedido e a previsão de entrega

```excel
=DIAS([@[Data Prevista]];[@[Data do Pedido]])
```

### Exercício 06 — Classificar o prazo

Indicar `No prazo` quando a data prevista for menor ou igual à data limite. Caso contrário, indicar `Atrasado`.

```excel
=SE([@[Data Prevista]]<=[@[Data Limite]];"No prazo";"Atrasado")
```

### Exercício 07 — Consultar cliente e tratar ausência de correspondência

Retornar o nome do cliente com base no código informado.

```excel
=SEERRO(PROCX($A3;TabelaClientesAula03[Código Cliente];TabelaClientesAula03[Nome do Cliente]);"Cliente não encontrado")
```

Para retornar o segmento, como consulta complementar:

```excel
=SEERRO(PROCX($A3;TabelaClientesAula03[Código Cliente];TabelaClientesAula03[Segmento]);"Não encontrado")
```

### Desafio — Extrair o mês do pedido

```excel
=TEXTO([@[Data do Pedido]];"mmmm")
```

## Resultados de referência

- Os códigos `PED-1001` a `PED-1006` têm prefixo `PED` e sufixos numéricos de quatro dígitos.
- O tratamento de texto remove espaços excedentes dos nomes cadastrados.
- A consulta dos códigos `C001` e `C004` retorna Ana Souza e Diego Alves, respectivamente.
- A consulta do código `C009` retorna `Cliente não encontrado`.
- As datas dos pedidos da base pertencem a dezembro de 2026; o desafio retorna `dezembro` para esses registros.

## Aplicação prática

O tratamento de textos e datas contribui para a padronização e a qualidade dos dados. Em operações logísticas, esses recursos podem auxiliar na identificação de pedidos, limpeza de cadastros e acompanhamento de prazos.

## Conhecimentos desenvolvidos

- Extração e combinação de textos.
- Padronização de informações.
- Cálculo de intervalos entre datas.
- Classificação de prazos.
- Tratamento de erros em consultas.
- Preparação de dados para análise.
