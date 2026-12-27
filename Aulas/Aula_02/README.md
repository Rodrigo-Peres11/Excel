# Aula 02 — Funções Condicionais e Cálculos por Critérios

## Objetivo

Calcular custos, quantidades e médias considerando critérios específicos, além de classificar pedidos conforme o valor do frete.

## Conteúdos estudados

- **SOMASES:** soma valores que atendem a um ou mais critérios.
- **CONT.SES:** conta registros que atendem a múltiplos critérios.
- **MÉDIASES:** calcula a média dos valores que atendem a critérios.
- **SE:** avalia uma condição lógica e retorna resultados diferentes conforme o teste.

## Exercícios e resoluções

As fórmulas abaixo consideram as tabelas estruturadas presentes na planilha.

### Exercício 01 — Custo total de frete por transportadora

```excel
=SOMASES(TabelaPedidosAula02[Valor Frete];TabelaPedidosAula02[Transportadora ID];[@[Transportadora ID]])
```

### Exercício 02 — Quantidade de pedidos por transportadora

```excel
=CONT.SES(TabelaPedidosAula02[Transportadora ID];[@[Transportadora ID]])
```

### Exercício 03 — Frete médio por transportadora

```excel
=MÉDIASES(TabelaPedidosAula02[Valor Frete];TabelaPedidosAula02[Transportadora ID];[@[Transportadora ID]])
```

### Exercício 04 — Classificação do custo do frete

Classificar como `Alto Custo` os pedidos com frete igual ou superior a R$ 300; os demais são classificados como `Custo Regular`.

```excel
=SE([@[Valor Frete]]>=300;"Alto Custo";"Custo Regular")
```

### Desafio — Transportadoras com custo total superior a R$ 500

Calcular o custo total por transportadora e aplicar uma condição sobre o resultado.

```excel
=SOMASES(TabelaPedidosAula02[Valor Frete];TabelaPedidosAula02[Transportadora ID];A5)
```

```excel
=SE(C5>500;"Acima";"Abaixo")
```

## Resultados de referência

Com os cinco pedidos da base:

| Transportadora | Custo total | Quantidade de pedidos | Frete médio |
|---|---:|---:|---:|
| Alfa | R$ 560,00 | 2 | R$ 280,00 |
| Beta | R$ 190,00 | 1 | R$ 190,00 |
| Gama | R$ 380,00 | 1 | R$ 380,00 |
| Delta | R$ 420,00 | 1 | R$ 420,00 |
| **Total** | **R$ 1.550,00** | **5** | **R$ 310,00** |

No desafio, a transportadora Alfa é a única com custo total superior a R$ 500.

## Aplicação prática

As funções condicionais permitem segmentar dados e produzir indicadores por transportadora, categoria, período ou outra dimensão operacional. Podem ser utilizadas para acompanhar despesas, volume de pedidos e custos médios.

## Conhecimentos desenvolvidos

- Cálculos com múltiplos critérios.
- Contagem e média condicionais.
- Aplicação de testes lógicos.
- Classificação de registros.
- Construção de indicadores operacionais.
