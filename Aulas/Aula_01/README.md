# Aula 01 — Funções de Busca

## Objetivo

Aplicar funções de busca para localizar informações em tabelas relacionadas, utilizando o identificador da transportadora para completar os dados dos pedidos.

## Conteúdos estudados

- **PROCX:** localiza um valor em um intervalo e retorna o valor correspondente de outro intervalo.
- **ÍNDICE:** retorna o conteúdo de uma posição em uma matriz.
- **CORRESP:** identifica a posição de um valor em um intervalo.
- **ÍNDICE + CORRESP:** combinação utilizada para realizar buscas flexíveis.

## Base utilizada

- `Pedidos`: pedidos e respectivos identificadores de transportadora.
- `Transportadoras`: cadastro de IDs, nomes e regiões.
- `Desafio_105`: consulta de um código de transportadora inexistente.

## Exercícios e resoluções

### Exercício 01 — Buscar o nome da transportadora

Na tabela `Pedidos`, retornar o nome da transportadora correspondente ao ID informado.

```excel
=PROCX([@[Transportadora ID]];TabelaTransportadoras[ID];TabelaTransportadoras[Transportadora];"Não encontrada")
```

### Exercício 02 — Buscar a região da transportadora

Retornar a região cadastrada para o ID da transportadora.

```excel
=PROCX([@[Transportadora ID]];TabelaTransportadoras[ID];TabelaTransportadoras[Região];"Não encontrada")
```

### Exercício 03 — Tratar código não cadastrado

Na aba `Desafio_105`, pesquisar o ID 105 e apresentar uma mensagem quando não houver correspondência.

```excel
=PROCX(B5;TabelaTransportadoras[ID];TabelaTransportadoras[Transportadora];"Não encontrada")
```

Resultado esperado: `Não encontrada`.

### Exercício 04 — Reproduzir a busca com ÍNDICE e CORRESP

Retornar o nome da transportadora utilizando a combinação das duas funções.

```excel
=ÍNDICE(TabelaTransportadoras[Transportadora];CORRESP([@[Transportadora ID]];TabelaTransportadoras[ID];0))
```

## Referência dos resultados

| ID | Transportadora | Região |
|---:|---|---|
| 101 | Alfa | Sudeste |
| 102 | Beta | Sul |
| 103 | Gama | Nordeste |
| 104 | Delta | Centro-Oeste |

## Aplicação prática

As funções de busca permitem relacionar cadastros e bases operacionais sem precisar localizar manualmente cada informação. Em um cenário logístico, podem apoiar consultas de transportadoras, clientes, regiões e pedidos.

## Conhecimentos desenvolvidos

- Busca de informações por identificadores.
- Cruzamento de tabelas.
- Utilização de correspondência exata.
- Tratamento de valores não encontrados.
- Combinação de funções para consultas.
