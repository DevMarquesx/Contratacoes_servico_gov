# Análise textual de contratações públicas em São Paulo em 2025

Quais temas aparecem com mais frequência nas descrições das contratações públicas e como eles variam entre os órgãos? O projeto usa o campo `objetoCompra` para identificar demandas recorrentes e comparar os perfis de contratação. Essa leitura ajuda a localizar demandas que merecem uma análise mais detalhada no planejamento de compras.

## Recorte e base

| Critério | Recorte da análise |
| --- | --- |
| Unidades compradoras | São Paulo (SP) |
| Modalidade | Pregão Eletrônico, código 5 na API do Compras.gov.br |
| Datas de publicação consultadas no PNCP | 01/01/2025 a 31/12/2025 |
| Datas de publicação encontradas na base | 02/01/2025 a 30/12/2025 |
| Registros coletados e analisados | **39.388**, em 79 páginas |
| Data da execução registrada | 07/10/2026 |

O total coletado coincide com o informado pela API nessa execução. A checagem encontrou zero IDs de compra duplicados e zero descrições ausentes.

## Como a análise foi feita

1. Coletamos as páginas da API de Dados Abertos do Compras.gov.br com os filtros acima.
2. Preparamos as descrições para contar palavras e pares de palavras.
3. Aplicamos regras de palavras-chave às descrições completas. A primeira regra compatível atribuiu uma categoria a cada contratação. Registros sem correspondência ficaram em **Outros**.
4. Contamos as categorias na base inteira e comparamos sua distribuição nos dez órgãos com mais registros.

## Resultados

| Categoria | Contratações | % da base |
| --- | ---: | ---: |
| Outros | 14.978 | 38,03% |
| Tecnologia/TI | 11.219 | 28,48% |
| Saúde | 8.423 | 21,38% |
| Manutenção e Serviços | 2.385 | 6,06% |
| Alimentação | 2.383 | 6,05% |

Tecnologia/TI e Saúde lideraram entre os temas identificados e somaram 49,9% da base. No texto tratado, **“medicamentos”** foi a palavra mais frequente, com 3.417 ocorrências, e **“gêneros alimentícios”** foi o par mais frequente, com 1.549 ocorrências. A frequência de palavras conta ocorrências no texto. Os percentuais temáticos usam o número de contratações.

Os dez órgãos com mais registros reuniram **25.263 contratações (64,1%)**. Na Secretaria de Estado da Saúde, 4.196 de 10.552 registros foram classificados em Saúde (39,8%). Na Administração Penitenciária, Alimentação liderou com 1.216 de 3.088 registros (39,4%), ante 6,1% na base inteira.

## Limites da análise

- **Outros** reuniu 38,03% dos registros. Uma validação manual de descrições classificadas e de registros em Outros permitiria estimar erros e orientar ajustes nas regras.
- Cada descrição recebe uma única categoria. Palavras-chave curtas podem coincidir com partes de outras palavras, e as regras podem deixar passar sinônimos.
- Os resultados são descritivos e se referem a uma UF, uma modalidade e um ano.

## Como executar

Abra [`analise_contratacoes.ipynb`](./analise_contratacoes.ipynb) no Jupyter ou no Google Colab. Execute as células em ordem, com acesso à internet para instalar as dependências, baixar os recursos do NLTK e consultar a API. As tabelas e os gráficos salvos documentam a execução acima. Como a API pode receber correções retroativas, uma nova execução pode retornar uma base diferente.

## Fonte e uso

Os registros têm publicação no [Portal Nacional de Contratações Públicas (PNCP)](https://www.gov.br/pncp/pt-br) e foram consultados pela [API de Dados Abertos do Compras.gov.br](https://dadosabertos.compras.gov.br/swagger-ui/index.html), no endpoint `/modulo-contratacoes/1_consultarContratacoes_PNCP_14133`. Consulte a fonte oficial para as condições de uso dos dados.
