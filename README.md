# Dataset de orçamentos-base de escolas públicas do estado da Bahia

Orçamentos-base de **57 obras de construção de escolas estaduais da Bahia**, licitadas pela Companhia de Desenvolvimento Urbano do Estado da Bahia (CONDER), padronizados em uma mesma estrutura analítica de projeto (EAP).

O dataset foi construído no Trabalho de Conclusão de Curso *Estimativa de custos de escolas públicas na Bahia: construção de dataset e modelagem preditiva com machine learning* (Engenharia Civil, Escola Politécnica da Universidade Federal da Bahia, 2026).

## Resumo

| Item | Valor |
|---|---|
| Orçamentos | 57 (de 55 licitações; duas licitações têm dois lotes) |
| Escolas atendidas | 222 |
| Tipo de obra | Construção ou ampliação de escolas (sem reforma) |
| Data-base dos preços | março de 2021 a novembro de 2023 |
| Regime de contratação | 53 tradicionais e 4 semi-integradas |
| Custo por m² na data-base | R$ 2.905,96 a R$ 6.045,17 |

**Os valores estão na data-base de cada orçamento, sem correção monetária.** Para comparar orçamentos de datas diferentes, é preciso corrigir os valores por um índice de custo da construção (no TCC, foi usado o INCC-DI da Fundação Getulio Vargas). A série do índice não faz parte deste repositório.

## Origem dos dados

Os orçamentos são documentos públicos, publicados com os editais no portal de licitações da CONDER (https://applicitacao.conder.ba.gov.br). De cada edital foram usados:

- a **planilha orçamentária** (orçamento-base), de onde vêm o custo e a data-base;
- o **quadro de áreas** do projeto, de onde vem a área construída.

### Seleção dos orçamentos

1. Foram identificadas 111 licitações de construção, ampliação, reforma ou modernização de unidades escolares.
2. Destas, 93 tinham o orçamento-base publicado com o edital.
3. Foram retiradas 3 licitações: duas de contratação integrada, sem anteprojeto publicado e, por isso, sem quadro de áreas, e uma que reúne obras viárias e uma escola no mesmo contrato, sem separar os custos de projetos e de administração.
4. Restaram 92 orçamentos, separados pelo tipo de intervenção: 57 de construção sem reforma, 25 de construção com reforma e 10 só de reforma ou modernização.
5. Este repositório traz os **57 orçamentos de construção sem reforma**. Nas obras com reforma, parte do custo paga serviços em prédios existentes, que não entram na área construída do edital. Foram considerados sem reforma os orçamentos cujo objeto principal é a construção ou a ampliação de escolas. Quando o edital incluía, no mesmo terreno, serviços em prédios existentes, o orçamento permaneceu nesse grupo e o custo desses serviços foi mantido no custo total (coluna "Reformas de existentes" em `custo_por_etapa_eap.csv`), mas a área desses serviços não foi somada à área construída.

## Arquivos

```
LICENSE                     licença CC BY 4.0
README.md                   este arquivo
dados/
  orcamentos.csv            tabela com um registro por orçamento
  custo_por_etapa_eap.csv   custo de cada orçamento por categoria de etapa da EAP
  orcamentos.xlsx           as duas tabelas acima, em abas separadas
planilhas/
  LPxxx-aaaa_Orcamento-padrao.xlsx   as 57 planilhas no modelo padronizado
resultados/
  metricas_algoritmos.csv   MAPE, MdAPE e R² dos 14 algoritmos e do custo por m² médio no TCC
```

Os arquivos CSV usam ponto e vírgula como separador, vírgula como separador decimal e codificação UTF-8. Abrem direto no Excel em português.

### `dados/orcamentos.csv`

| Coluna | Descrição |
|---|---|
| `id` | Identificador do orçamento (licitação e ano; `_L2` indica o lote 2) |
| `licitacao` | Número da licitação na CONDER |
| `lote` | Lote da licitação (1 ou 2) |
| `n_escolas` | Número de unidades escolares do orçamento |
| `regime_contratacao` | Tradicional ou semi-integrada |
| `data_base` | Mês da base de preços do orçamento (AAAA-MM) |
| `base_de_precos` | Base de preços como escrita no edital |
| `fonte_data_base` | De onde veio a data-base: do edital ou, quando o edital não informa, da proposta da mesma licitação (3 orçamentos) |
| `area_construida_m2` | Área construída das edificações novas, somada para todas as escolas do orçamento, conforme o quadro de áreas (m²) |
| `custo_orcamento_rs` | Custo total do orçamento-base, com BDI, na data-base (R$), igual ao total da planilha padronizada |
| `valor_divulgado_conder_rs` | Valor do orçamento divulgado pela CONDER (R$), para conferência |
| `custo_m2_rs` | Custo por m² na data-base: `custo_orcamento_rs` / `area_construida_m2` (R$/m²) |
| `arquivo_planilha` | Nome da planilha padronizada na pasta `planilhas/` |

### `dados/custo_por_etapa_eap.csv`

Para cada orçamento, o custo (R$, na data-base, com BDI) de cada categoria de etapa da EAP: reformas de existentes, demolições, projetos, administração da obra, implantação, bloco pedagógico e módulos de salas, auditório ou teatro, refeitório ou restaurante, quadra poliesportiva coberta, campo society e pista, piscina e vestiário, subestação, edificações anexas, reservatórios e ETE, arena de lutas e outros. A soma das categorias é igual ao custo total do orçamento.

### `planilhas/`

Cada orçamento transcrito para o mesmo modelo de planilha: código da EAP, código da composição, descrição, unidade, quantidade, custo unitário sem BDI, valor unitário com BDI, valor parcial e BDI da tarefa. O cabeçalho traz a base de preços, os encargos sociais, o BDI, a área construída e o valor divulgado pela CONDER. O texto do objeto no cabeçalho está limitado a 200 caracteres.

### `resultados/metricas_algoritmos.csv`

Desempenho, no TCC, de 14 algoritmos de regressão e do custo por m² médio na previsão do custo total dos 57 orçamentos. São os valores das Tabelas 8 e 9 do TCC. Para o cálculo, os custos foram corrigidos pelo INCC-DI até julho de 2026. A validação foi deixa-uma-licitação-de-fora (os dois lotes de uma mesma licitação saem juntos), com escolha dos hiperparâmetros por busca aninhada. Foram usados dois cenários de variáveis de entrada: só a área construída e quatro variáveis (área construída, número de escolas, regime de contratação e ano da data-base).

| Coluna | Descrição |
|---|---|
| `cenario` | Só área construída ou quatro variáveis |
| `algoritmo` | Nome do algoritmo; `Custo por m² médio` é a referência de comparação (custo médio por m² das obras de treino × área da obra testada) |
| `mape_pct` | Erro percentual absoluto médio (%): média de \|custo previsto − custo real\| / custo real × 100 |
| `mdape_pct` | Mediana do erro percentual absoluto (%): mediana de \|custo previsto − custo real\| / custo real × 100 |
| `r2` | Coeficiente de determinação do custo total |

As previsões obra a obra não estão no repositório, porque estão em valores corrigidos pelo INCC-DI.

## Como citar

NUNES, L. S. **Dataset de orçamentos-base de escolas públicas do estado da Bahia**: editais da CONDER de 2021 a 2024. GitHub, 2026. Base de dados. Disponível em: https://github.com/lorranasnunes/dataset-orcamentos-escolas-conder.

NUNES, L. S. **Estimativa de custos de escolas públicas na Bahia**: construção de dataset e modelagem preditiva com machine learning. 2026. Trabalho de Conclusão de Curso (Bacharelado em Engenharia Civil) – Escola Politécnica, Universidade Federal da Bahia, Salvador, 2026.

## Licença

Creative Commons Atribuição 4.0 Internacional (CC BY 4.0). Os dados podem ser usados, inclusive em outros trabalhos, desde que a fonte seja citada. Ver o arquivo `LICENSE`.
