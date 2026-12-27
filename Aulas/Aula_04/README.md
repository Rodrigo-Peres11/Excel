# Aula 04 — Matrizes Dinâmicas

## Objetivo

Utilizar funções de matrizes dinâmicas do Excel 365 para filtrar, identificar valores únicos e classificar registros automaticamente.

## Conteúdos estudados

| Função | Aplicação |
|---|---|
| **FILTRO** | Retorna registros que atendem a uma condição. |
| **ÚNICO** | Retorna valores distintos de uma lista ou matriz. |
| **CLASSIFICAR** | Classifica uma matriz por uma de suas colunas. |
| **CLASSIFICARPOR** | Classifica uma matriz utilizando uma ou mais matrizes de referência. |

## Base utilizada

A planilha contém dez pedidos, com informações de cliente, cidade, transportadora, datas, status e valor do frete.

## Exercícios e resoluções

Considere que a base esteja formatada como uma tabela chamada `Tabela1`.

### Exercício 01 — Listar pedidos atrasados

```excel
=FILTRO(Tabela1;Tabela1[Status]="Atrasado";"Nenhum pedido encontrado")
```

### Exercício 02 — Filtrar pedidos de uma transportadora

Exemplo para a transportadora Alfa:

```excel
=FILTRO(Tabela1;Tabela1[Transportadora]="Alfa";"Nenhum pedido encontrado")
```

### Exercício 03 — Listar transportadoras sem duplicidades

```excel
=ÚNICO(Tabela1[Transportadora])
```

### Exercício 04 — Classificar pela data prevista de entrega

```excel
=CLASSIFICAR(Tabela1;6;1)
```

O argumento `6` representa a sexta coluna da tabela (Data Entrega Prevista) e `1` indica ordem crescente.

### Exercício 05 — Classificar pelo valor do frete, do maior para o menor

```excel
=CLASSIFICARPOR(Tabela1;Tabela1[Valor Frete];-1)
```

### Exercício 06 — Filtrar pedidos atrasados e ordenar pelo maior frete

```excel
=CLASSIFICARPOR(FILTRO(Tabela1;Tabela1[Status]="Atrasado");FILTRO(Tabela1[Valor Frete];Tabela1[Status]="Atrasado");-1)
```

## Resultados de referência

- A lista de transportadoras distintas contém Alfa, Beta, Gama e Delta.
- A base apresenta quatro pedidos com status `Atrasado`.
- O maior valor de frete da base é R$ 610,00.
- O filtro combinado permite priorizar os pedidos atrasados com maiores custos de frete.

## Aplicação prática

As matrizes dinâmicas facilitam a criação de listas atualizadas e análises sem a necessidade de aplicar filtros manuais repetidamente. Podem apoiar o acompanhamento de pedidos, a identificação de transportadoras e a priorização de entregas.

## Conhecimentos desenvolvidos

- Filtragem dinâmica de registros.
- Identificação de valores únicos.
- Classificação crescente e decrescente.
- Combinação de funções de matriz dinâmica.
- Automatização de consultas em planilhas.

## Observação sobre o arquivo

A planilha disponibilizada contém a base de dados utilizada na aula. As fórmulas de resolução estão documentadas nesta página para facilitar a consulta e a reprodução dos exercícios.
