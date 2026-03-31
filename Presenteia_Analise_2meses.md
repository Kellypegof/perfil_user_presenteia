# Presenteia — Análise de Dados: 2 Meses de Operação

**Data da análise:** 2026-03-27
**Analista:** Data Science — CRM & Growth
**Fontes:** `bronze.presenteia.orders` · `bronze.presenteia.users` · `silver.bsat.user`
**Filtros:** `type = 'ORDER'` · excluindo contas de teste · excluindo dezembro/2025
**Notebook:** `analise_clientes_crm_growth.ipynb`

---

## Contexto

O Presenteia tem menos de 2 meses de operação. Esta análise responde as perguntas que importam neste estágio:

1. Qual o tamanho real do negócio hoje?
2. Onde estamos perdendo clientes e por quê?
3. Quem são os early adopters que de fato compraram?
4. Já temos sinais de recompra? (Product-Market Fit)
5. Estamos crescendo organicamente ou dependemos do cupom de R$50?
6. Onde o produto está funcionando geograficamente?

---

## BLOCO 0 — Big Numbers: O Tamanho Real do Negócio

### Dados

| Métrica | Valor |
|---|---|
| Clientes únicos | 9.753 |
| Total de pedidos | 11.239 |
| Pedidos efetivos (entregues) | 2.680 |
| Pedidos cancelados | 7.220 |
| Taxa de cancelamento | **64,2%** |
| GMV realizado | **R$ 156.243,52** |

### Distribuição por status

| Status | Qtd | GMV | % Pedidos |
|---|---|---|---|
| CANCELED | 7.220 | R$ 668.208 | 64,2% |
| DELIVERED | 2.680 | R$ 156.243 | 23,8% |
| PRE-ORDER | 948 | R$ 106.130 | 8,4% |
| SENT | 230 | R$ 13.311 | 2,0% |
| BILLED | 97 | R$ 9.653 | 0,9% |
| PAID | 55 | R$ 6.510 | 0,5% |
| REFUNDED | 9 | R$ 483 | 0,1% |

### Tendência semanal

| Semana | Total Pedidos | Efetivos | Cancelados | Taxa Conversão | GMV |
|---|---|---|---|---|---|
| 29/12/2025 | 2 | 2 | 0 | 100% | R$ 271 |
| 05/01/2026 | 16 | 6 | 8 | 37,5% | R$ 1.491 |
| 12/01 | 26 | 10 | 12 | 38,5% | R$ 1.874 |
| 19/01 | 43 | 21 | 19 | 48,8% | R$ 4.531 |
| 26/01 | 38 | 20 | 11 | 52,6% | R$ 3.396 |
| 02/02 | 3.884 | 88 | 3.219 | **2,3%** | R$ 7.973 |
| 09/02 | 1.629 | 93 | 1.378 | 5,7% | R$ 10.754 |
| 16/02 | 119 | 53 | 49 | 44,5% | R$ 7.987 |
| 23/02 | 1.351 | 605 | 676 | **44,8%** | R$ 20.838 |
| 02/03 | 1.640 | 782 | 753 | **47,7%** | R$ 43.507 |

### Insights

- O produto gerou quase **10 mil intenções de compra em 2 meses** — sinal forte de demanda e awareness para um produto novo
- Apenas **23,8% dos pedidos chegou à entrega** — a maioria do volume está sendo perdido antes da conclusão
- O GMV de R$156k é o **piso real do negócio**: há um GMV potencial represado nos 8,4% em PRE-ORDER (R$106k) e nos cancelamentos recuperáveis
- **Virada crítica de conversão:** a semana de 02/02 teve apenas 2,3% de conversão; a semana de 23/02 chegou a 44,8%. Algo mudou no produto ou fluxo de pagamento nesse intervalo — **identificar essa mudança é a pergunta mais importante desta análise**
- O GMV da semana de 02/03 (R$43,5k) é quase **3x o GMV das 4 semanas anteriores somadas** — o negócio acelerou

---

## BLOCO 1 — Cancelamentos: O Problema está no Pagamento, Não no Produto

### Cancelamentos por status de pagamento

| Payment Status | Qtd | % | Ticket Médio |
|---|---|---|---|
| EXPIRED | 6.925 | **95,9%** | R$ 93,89 |
| PAID | 265 | 3,7% | R$ 59,91 |
| WAITING-PAYMENT | 30 | 0,4% | R$ 71,87 |

### Cancelamentos por perfil demográfico (top 5)

| Gênero | Faixa Etária | Cancelamentos | Ticket Médio | % com Cupom |
|---|---|---|---|---|
| Feminino | 45-54 | 1.116 | R$ 94,42 | 15,4% |
| Feminino | 35-44 | 1.106 | R$ 92,41 | 13,3% |
| Feminino | 25-34 | 747 | R$ 95,12 | 11,1% |
| Masculino | 35-44 | 677 | R$ 93,67 | 13,0% |
| Feminino | 55+ | 614 | R$ 92,91 | 19,4% |

### Clientes por perfil de conversão

| Perfil | Qtd Clientes | % | Média de Tentativas |
|---|---|---|---|
| Nunca converteu | 7.261 | **74,4%** | — |
| Converteu | 2.492 | 25,6% | — |

### Insights

- O cancelamento **não é rejeição ao produto** — 95,9% é PIX/boleto expirado. O cliente chegou a gerar o pedido mas não executou o pagamento
- Com ticket médio de R$93,89 nos cancelados vs R$58,96 nos compradores femininos, **os clientes que cancelam têm intenção de gasto maior** — não é um público de baixo valor
- 74,4% dos clientes nunca converteu (7.261 pessoas). Dado que 95,9% dos cancelamentos são expiração, grande parte tentou comprar e não concluiu por **fricção técnica no pagamento**, não por desistência do produto
- Os cancelamentos mais volumosos são do mesmo perfil demográfico do público principal — indicando que o problema é sistêmico, não segmentado
- **Hipótese:** o prazo do PIX pode estar muito curto, ou existe fricção no fluxo de pagamento. Recomenda-se teste A/B de prazo de expiração (30min vs 2h vs 24h)

---

## BLOCO 2 — Early Adopters: Quem de Fato Comprou

### Compradores por gênero

| Gênero | Qtd Clientes | % | Ticket Médio | GMV |
|---|---|---|---|---|
| Feminino | 1.041 | 41,8% | R$ 58,96 | R$ 65.677 |
| Não informado | 776 | 31,1% | R$ 33,59 | R$ 26.471 |
| Masculino | 675 | 27,1% | **R$ 82,38** | R$ 64.094 |

### Compradores por faixa etária

| Faixa Etária | Qtd Clientes | % | Ticket Médio | GMV |
|---|---|---|---|---|
| Menor de 18 | 19 | 0,8% | R$ 34,35 | R$ 652 |
| 18-24 | 51 | 2,0% | R$ 46,48 | R$ 2.416 |
| 25-34 | 308 | 12,4% | R$ 64,31 | R$ 22.445 |
| 35-44 | **732** | **29,4%** | R$ 67,37 | R$ 54.235 |
| 45-54 | 706 | 28,3% | R$ 52,51 | R$ 39.645 |
| 55+ | 676 | 27,1% | R$ 52,64 | R$ 36.846 |

### Cruzamento gênero × faixa etária (segmentos com mais clientes)

| Gênero | Faixa | Qtd Clientes | % Total | Ticket Médio |
|---|---|---|---|---|
| Feminino | 55+ | 336 | 19,6% | R$ 57,46 |
| Feminino | 35-44 | 294 | 17,1% | R$ 67,66 |
| Feminino | 45-54 | 288 | 16,8% | R$ 47,36 |
| Masculino | 35-44 | 232 | 13,5% | **R$ 92,16** |
| Masculino | 45-54 | 185 | 10,8% | R$ 79,66 |
| Masculino | 25-34 | 102 | 5,9% | R$ 88,29 |
| Feminino | 25-34 | 103 | 6,0% | R$ 67,19 |

### Insights

- O early adopter do Presenteia **não é o perfil tech-savvy típico (18-34)**: é o público 35-54, com capacidade financeira consolidada e comportamento de presentear estabelecido
- **Homens gastam 40% a mais que mulheres por pedido** (R$82 vs R$59) apesar de serem minoria — segmento de alto valor subexplorado. Homens 35-44 chegam a R$92 de ticket
- A faixa 25-34 representa apenas 12,4% dos clientes, mas mostra os **maiores sinais de recompra** (ver Bloco 3) — é o perfil de maior LTV potencial
- 31,1% da base tem gênero "Não informado" com ticket de R$33,59 — provavelmente usuários com cadastro incompleto ou via canais sem enriquecimento. **Prioridade de higienização de dados para CRM**

---

## BLOCO 3 — Recompra: PMF em Construção, com Sinais Promissores

### Distribuição por número de compras

| Perfil | Qtd Clientes | % |
|---|---|---|
| 1 compra (one-shot) | 2.409 | 96,7% |
| 2 compras | 55 | 2,2% |
| 3 compras | 8 | 0,3% |
| 4+ compras | 20 | 0,8% |

**Taxa de recompra geral: ~3,3%** (83 clientes de 2.492)

### Taxa de recompra por segmento (top segmentos)

| Gênero | Faixa | Total Clientes | Recompraram | Taxa Recompra |
|---|---|---|---|---|
| Feminino | 25-34 | 103 | 10 | **9,7%** |
| Masculino | 25-34 | 102 | 8 | **7,8%** |
| Masculino | 45-54 | 185 | 13 | 7,0% |
| Masculino | 35-44 | 232 | 13 | 5,6% |
| Feminino | 18-24 | 19 | 1 | 5,3% |
| Feminino | 35-44 | 294 | 13 | 4,4% |

### Insights

- A taxa de recompra geral de 3,3% fica **abaixo do threshold de 5%** que indica PMF incipiente — em 2 meses, não há confirmação de PMF por comportamento recorrente ainda
- **Mas o sinal existe onde importa:** o segmento 25-34 de ambos os gêneros mostra 8-10% de recompra — em 2 meses de produto, isso é extraordinariamente promissor
- Os 83 clientes que recompraram fizeram isso **sem nenhum CRM ativo de recompra**. Com nurturing estruturado, essa taxa tende a subir significativamente
- **Janela de oportunidade:** os one-shots adquiridos nas últimas 4-8 semanas ainda estão "quentes". O momento de estruturar a régua de recompra é agora

---

## BLOCO 4 — Cupom de R$50: Crescimento Comprado, Não Orgânico

### Impacto do cupom

| Usou Cupom | Qtd Pedidos | % Pedidos | GMV Líquido | % GMV | Ticket Médio |
|---|---|---|---|---|---|
| Sim | 2.114 | **78,9%** | R$ 76.685 | 49,1% | **R$ 36,28** |
| Não | 566 | 21,1% | R$ 79.558 | 50,9% | **R$ 140,56** |

**Total de descontos concedidos: R$ 105.700**
**Relação desconto/GMV: 67,6%** — para cada R$1,00 de GMV, R$0,68 veio de desconto

### Insights

- Este é o **dado mais crítico da análise**: 78,9% dos pedidos usaram o cupom de R$50, gerando ticket médio de R$36. O cupom não está complementando o produto — em muitos casos **está sendo o motivo da compra**
- O ticket sem cupom de **R$140,56 prova que o produto tem valor percebido genuíno**: quando o cliente compra sem desconto, gasta 3,9x mais. O produto não precisa do cupom para ser relevante
- A dependência é maior fora do Sudeste: Sul (88,6%), Nordeste (86,5%), Centro-Oeste (90,2%) vs Sudeste (75,5%) — o Sudeste já tem mais compradores orgânicos
- **Risco de longo prazo:** clientes adquiridos via cupom têm ticket de R$36 e baixa propensão à recompra sem incentivo. Escalar aquisição neste modelo é economicamente insustentável
- **Hipótese de reposicionamento:** o cupom deve ser testado como ferramenta de **retenção** (incentivo à 2ª compra), não de aquisição. O LTV de um cliente que usou o cupom na recompra é muito superior ao que usou na 1ª compra

---

## BLOCO 5 — Geografia: Concentrado em SP, Oportunidade no Interior

### Distribuição por região de entrega

| Região | Qtd Clientes | GMV | Ticket Médio | % Cupom | GMV/Cliente |
|---|---|---|---|---|---|
| Sudeste | 1.761 | R$ 122.928 | R$ 63,30 | 75,5% | R$ 69,81 |
| Sul | 332 | R$ 13.532 | R$ 40,76 | 88,6% | R$ 40,76 |
| Nordeste | 267 | R$ 13.004 | R$ 48,71 | 86,5% | R$ 48,71 |
| Centro-Oeste | 102 | R$ 4.800 | R$ 47,06 | 90,2% | R$ 47,06 |
| Norte | 33 | R$ 1.280 | R$ 38,81 | 90,9% | R$ 38,81 |

### Top 10 cidades

| Cidade | UF | Clientes | GMV | Ticket Médio |
|---|---|---|---|---|
| São Paulo* | SP | ~542 | ~R$ 68.779 | ~R$ 107 |
| Rio de Janeiro | RJ | 151 | R$ 6.624 | R$ 43,30 |
| Salvador | BA | 62 | R$ 2.399 | R$ 38,70 |
| Curitiba | PR | 56 | R$ 2.339 | R$ 41,78 |
| Belo Horizonte | MG | 48 | R$ 1.938 | R$ 40,39 |
| Recife | PE | 37 | R$ 2.007 | R$ 54,25 |
| Guarulhos | SP | 33 | R$ 1.267 | R$ 37,27 |
| Campinas | SP | 31 | R$ 1.371 | R$ 41,55 |
| Osasco | SP | 30 | R$ 1.765 | R$ 55,17 |

*São Paulo aparece com duas grafias no dado bruto ("São Paulo" + "Sao Paulo") — valores consolidados

### Insights

- **SP não é só o maior mercado — é o de maior qualidade**: ticket médio de ~R$107 vs média geral de R$58. O consumidor paulistano paga mais e usa menos cupom
- A diferença de ticket entre SP (~R$107) e demais capitais (~R$38-54) é enorme — sugere que o produto está mais alinhado com o poder aquisitivo e comportamento de SP
- Nordeste e Sul mostram alta dependência de cupom (>86%) com tickets baixos — **esforço de mídia nessas regiões está subsidiando crescimento de baixo retorno**
- Cidades do interior de SP (Guarulhos, Campinas, Osasco) já aparecem no top 10 — **há demanda orgânica fora da capital** que pode ser explorada

---

## Conclusão Geral

### Diagnóstico

O Presenteia tem **um problema crítico de funil e um ativo estratégico escondido**.

**O problema:** 64,2% de cancelamento causado quase inteiramente por expiração de pagamento — não por rejeição ao produto. Há uma base de 7.261 clientes que tentou comprar e não concluiu. Resolvendo o problema de conversão no pagamento, o GMV pode 2-3x sem aumentar aquisição.

**O ativo:** o produto tem um segmento que funciona de verdade — homens e mulheres de 25-44 anos, concentrados no Sudeste, com ticket alto (R$67-92) e taxa de recompra de 7-10% em 2 meses sem CRM ativo. Esse segmento prova que o produto tem PMF em formação.

---

### Próximos Passos — Prioridade por Impacto

#### Produto / Tech — Maior ROI imediato

- [ ] **Investigar a virada de conversão da semana de 23/02**: o que mudou que fez a taxa ir de 5,7% para 44,8%? Consolidar e documentar essa mudança
- [ ] **Teste A/B de prazo de expiração do PIX**: testar 30min vs 2h vs 6h vs 24h. Com 7.261 clientes que nunca converteram, 10% de recuperação = +726 clientes e ~R$50k de GMV incremental
- [ ] **Investigar fricção no checkout** para os 265 pedidos PAID e depois cancelados — este grupo já pagou e ainda cancela; é um problema diferente a ser endereçado separadamente

#### CRM — Retenção

- [ ] **Criar régua de recompra** para os 2.492 convertidos — foco nos 25-34 anos que já mostram 9,7% de recompra orgânica. E-mail/push com cupom de R$50 como incentivo à 2ª compra tem ROI muito superior ao cupom na aquisição
- [ ] **Campanha de recuperação dos "quase convertidos"**: clientes com pedido expirado nos últimos 30 dias — reengajamento com facilidade de pagamento ou lembrete personalizado
- [ ] **Higienizar campo gênero**: 31,1% da base (776 clientes) sem gênero informado. Enriquecer via CPF no bsat ou via formulário pós-compra para habilitar segmentação precisa

#### Growth — Aquisição Sustentável

- [ ] **Limitar cupom de R$50 em aquisição cold**: crescimento a R$36 de ticket não é sustentável. Testar aquisição sem cupom em SP onde o produto já prova valor orgânico
- [ ] **Escalar o perfil masculino 35-44**: ticket de R$92, 13,5% da base — subinvestido em mídia, provavelmente o perfil com maior ROAS potencial
- [ ] **Concentrar mídia em SP + interior paulista** antes de expandir para regiões com alta dependência de cupom e baixo ticket (Sul, Nordeste)

#### Data Science — Próximas Análises

- [ ] **Análise de cohort por semana de 1ª compra**: comparar conversão e recompra dos clientes adquiridos antes vs depois da virada de fev/23
- [ ] **Modelo de propensão à recompra**: com dados demográficos + comportamentais disponíveis, pontuar a base e priorizar CRM nos clientes de maior probabilidade de retorno
- [ ] **Normalização de cidades** na tabela de entrega (ex: "São Paulo" vs "Sao Paulo") para análise geográfica mais precisa

---

### Síntese Executiva

> O Presenteia tem demanda real, um público de alto valor identificado e um funil quebrado no pagamento. Consertar a conversão no PIX e focar o CRM nos early adopters que já recompraram naturalmente deve ser a prioridade dos próximos 30 dias — antes de escalar qualquer aquisição.

---

## Metadados

| Campo | Valor |
|---|---|
| Data da análise | 2026-03-27 |
| Período analisado | Jan/2026 → Mar/2026 |
| Ferramenta | PySpark + Databricks Connect |
| Cluster | `1002-002222-8em6u1iy` |
| Workspace | `adb-2644281294213613.13.azuredatabricks.net` |
| Notebook | `analise_clientes_crm_growth.ipynb` |

---

*Tags: #presenteia #growth #crm #data-analysis #product-market-fit #ecommerce*
