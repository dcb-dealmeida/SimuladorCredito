# Especificação Funcional e Regras de Negócio – Simulador Comparativo de Operações de Crédito (A vs B) – v1.0

**Versão:** v1.0 (Spec v1)
**Status:** Draft (pronto para implementação após inclusão de Glossário e Critérios de Aceite)
**Data:** 2026-02-12

---

## 1) Contexto e objetivo (mini‑PRD)

### 1.1 Problema

Comparar propostas/operações de crédito frequentemente exige padronizar premissas (prazo, carência, custos, forma de pagamento) e produzir rapidamente indicadores executivos (parcela, custo total, CET) para tomada de decisão.

### 1.2 Objetivo da V1

Disponibilizar um simulador que permita **configurar dois cenários (A e B)** e gerar:

* uma **tabela comparativa** com os principais campos e indicadores acordados;
* um **motor de cálculo por períodos (0..N)** com períodos mensais regulares;
* cálculo obrigatório de **CET (mensal, anual e total do período)** via **IRR** do fluxo de caixa do tomador;
* indicadores de **custo total da operação** e **custo total econômico**.

### 1.3 Usuário‑alvo

Profissionais que analisam alternativas de crédito (pessoa física/jurídica), que desejam comparar cenários com transparência e rastreabilidade.

### 1.4 Sucesso na V1

* Permitir preencher inputs em A e B e obter outputs consistentes.
* Reproduzir a lógica econômica dos custos (financiado, descontado, à parte) e sua inclusão/exclusão no CET.
* Produzir CET via IRR com períodos regulares, aceitando divergência marginal vs propostas com datas reais.

---

## 2) Escopo

### 2.1 Dentro do escopo (V1)

* Dois cenários independentes: **Cenário A** e **Cenário B**.
* Períodos mensais **regulares** (0..N).
* Formas de pagamento:

  * **PRICE**
  * **SAC**
  * **No vencimento (balloon)**
* Carência (em meses) e regras de juros na carência.
* Módulo de custos por cenário com 4 itens (IOF, TAC, Seguro, Outro).
* Custos com:

  * Tipo (Financiado / Descontado / À parte)
  * Recorrência (À vista / Mensal / Anual)
  * Entra no CET (Sim / Não)
* Outputs executivos: parcela 1, parcela média (estimada), pagamento médio mensal, juros total, total a pagar, custos totais e CET.

### 2.2 Fora do escopo (V1)

* Ajuste por dia útil/feriados (datas reais) para fins de cálculo de CET (usaremos períodos regulares).
* XIRR e fluxos com datas irregulares.
* Custo de oportunidade do colateral e modelagem de aplicação do valor contratado.
* Otimização/decisão automática (“melhor cenário”) — apenas comparação.

---

## 3) Modelo conceitual

### 3.1 Cenários

O simulador mantém **dois conjuntos completos de parâmetros e custos**, um para cada cenário.

### 3.2 Períodos

* **Períodos:** `t = 0..N` (N = prazo em meses)
* `t=0` representa o **desembolso/contratação**.
* `t=1..N` representam períodos mensais regulares.

### 3.3 Fluxos principais

* **Fluxo_CET[t]:** fluxo do tomador usado para calcular a taxa IRR (CET) com base **apenas** nos itens com `Entra no CET = Sim`.
* **Fluxo_Econômico[t]:** fluxo do tomador para custo econômico, incluindo também itens com `Entra no CET = Não`.

> Convenção de sinais (tomador):
>
> * Entrada de caixa (recebimento) = **positivo**
> * Saída de caixa (pagamentos/custos) = **negativo**

---

## 4) Entradas (inputs)

> Observação: os campos abaixo existem para **cada cenário (A e B)**, exceto quando indicado como “Global”.

### 4.1 Parâmetros do contrato

* **Modalidade** (texto)
* **Indexador** (texto) *(informativo na V1; a taxa entra como valor numérico de referência)*
* **Taxa de referência (am)** (número)
* **Spread (am)** (número)
* **Taxa total (am)** (calculada) = taxa_ref_am + spread_am
* **Prazo (meses)** = N (inteiro ≥ 1)

### 4.2 Datas (informativas na V1)

* **Data desembolso/contratação**
* **Data primeira parcela**
* **Data última parcela/vencimento**

> Na V1, as datas servem para exibição e registro. O cálculo assume períodos mensais regulares.

### 4.3 Carência e juros na carência

* **Carência (meses)** (inteiro ≥ 0, ≤ N)
* **Juros na carência (opção)**:

  * **Sim (mensal)**
  * **Não (1ª parcela)**
  * **Não (saldo devedor)**

### 4.4 Forma de pagamento

* **Forma de pagamento**: PRICE | SAC | No vencimento
* **Amortização do principal**: (mensal | trimestral | semestral | no vencimento)
* **Amortização dos juros**: (mensal | trimestral | semestral | no vencimento)

> Nota V1: o motor utiliza o cronograma mensal base (t=1..N). Frequências diferentes podem ser suportadas via lógica de “pagamento em determinados períodos” (ver seção 7), mas o escopo prioritário é mensal.

### 4.5 Base de comparação (valores)

* **Valor líquido a receber (VL)** (número) — valor alvo líquido no desembolso, **antes** de custos “à parte” pagos à vista.

---

## 5) Módulo de custos (por cenário)

### 5.1 Itens de custo (fixos)

Cada cenário possui **4 linhas**:

1. **IOF**
2. **TAC**
3. **Seguro**
4. **Outro** (nome livre)

Linhas com `Valor = 0` são ignoradas.

### 5.2 Campos por custo

* **Valor** (número)
* **Tipo** (enum): **Financiado** | **Descontado** | **À parte**
* **Recorrência** (enum): **À vista** | **Mensal** | **Anual**
* **Entra no CET** (enum): **Sim** | **Não**

### 5.3 Interpretação do campo “Valor”

* Se `Recorrência = À vista` → `Valor` = valor único (ocorre uma vez)
* Se `Recorrência = Mensal` → `Valor` = valor por mês (por ocorrência mensal)
* Se `Recorrência = Anual` → `Valor` = valor por ano (por ocorrência anual)

### 5.4 Regras de validação (Tipo × Recorrência)

* Se `Tipo = Financiado` → `Recorrência` deve ser **À vista**
* Se `Tipo = Descontado` → `Recorrência` deve ser **À vista**
* Se `Tipo = À parte` → `Recorrência` pode ser **À vista**, **Mensal** ou **Anual**

### 5.5 Calendário de ocorrência por Recorrência

* **À vista:** ocorre no período **t=0**
* **Mensal:** ocorre em cada período **t=1..N**
* **Anual:** ocorre nos períodos **t = 1, 13, 25, 37, ...** (≤ N)

### 5.6 Inclusão no CET vs custo econômico

* Se `Entra no CET = Sim` → o custo entra no **Fluxo_CET[t]**
* Se `Entra no CET = Não` → o custo **não** entra no Fluxo_CET[t], mas entra no **Fluxo_Econômico[t]**

---

## 6) Regras e Convenções Configuradas (Global)

### 6.1 Períodos regulares e IRR

* A V1 assume **períodos mensais regulares** (sem ajuste por dia útil/feriados).
* O **CET calculado** pode divergir marginalmente do CET de propostas que usem datas reais.

### 6.2 Conversões de taxa

* **Taxa mensal (am):** entrada base para cálculo.
* **Taxa anual efetiva (aa):** `(1 + taxa_am)^12 - 1`
* **Taxa total do período (N meses):** `(1 + taxa_am)^N - 1`

### 6.3 Arredondamento

* Definir padrão de arredondamento e casas decimais na implementação (recomendado: 2 casas para valores e 4–6 casas para taxas internas).

---

## 7) Motor de cálculo (por cenário)

### 7.1 Visão geral

O motor gera séries por período (0..N) e calcula:

* saldo e pagamentos do contrato;
* séries de custos conforme módulo de custos;
* fluxos do tomador (CET e econômico);
* CET via IRR do Fluxo_CET.

### 7.2 Componentes calculados (séries por período)

Para cada `t = 0..N`, gerar:

**(A) Série de custos por tipo/recorrência**

* `Custo_Financiado[t]`
* `Custo_Descontado[t]`
* `Custo_A_Parte[t]`
* `Custo_EntraCET[t]` (subset de custos marcados como Sim)
* `Custo_ExcluiCET[t]` (custos marcados como Não)

**(B) Série do contrato de crédito**

* `Saldo_Inicial[t]`
* `Juros_Calculado[t]`
* `Juros_Pago[t]`
* `Amortizacao_Principal[t]`
* `Pagamento_Contrato[t]` (= Juros_Pago + Amortizacao_Principal)
* `Saldo_Final[t]`

### 7.3 Inicialização (t=0)

Definições:

* `VL` = Valor líquido a receber (input)
* `CF0` = soma dos custos com `Tipo = Financiado` e ocorrência em `t=0`
* `CD0` = soma dos custos com `Tipo = Descontado` e ocorrência em `t=0`

Regras:

* **Principal contratado inicial (P0):** `P0 = VL + CD0 + CF0`

  * Intuição: custos “descontados” reduzem o líquido; para manter VL líquido, o principal precisa cobrir CD0. Custos financiados entram no principal.
* **Entrada de caixa do tomador em t=0 (base):** `+VL`
* **Custos “à parte” à vista (se houver) em t=0:** são saídas adicionais no fluxo (dependendo do flag Entra no CET).

### 7.4 Taxa do contrato

* `i` = taxa_total_am (por período mensal)

### 7.5 Carência

Se `Carencia = k`:

* Para `t = 1..k`: `Amortizacao_Principal[t] = 0`
* Juros são calculados sobre `Saldo_Inicial[t]`.

Tratamento conforme “Juros na carência”:

* **Sim (mensal):** `Juros_Pago[t] = Juros_Calculado[t]`
* **Não (1ª parcela):** `Juros_Pago[t] = 0` e acumular `Juros_Acumulado` para pagamento no primeiro período pós-carência
* **Não (saldo devedor):** `Juros_Pago[t] = 0` e `Juros_Calculado[t]` capitaliza no saldo (aumenta principal)

### 7.6 Geração de pagamentos por forma de pagamento

Definir `M` = número de períodos com pagamento de principal (em geral `N - k`).

#### 7.6.1 PRICE (após carência)

* Calcular a parcela base `PMT` para `M` períodos, com taxa `i` e principal no início da amortização (`P_amort`).
* Em períodos pós-carência:

  * `Pagamento_Contrato[t] = PMT` (salvo ajustes por juros acumulados, se aplicável)
  * `Juros_Pago[t] = Saldo_Inicial[t] * i`
  * `Amortizacao_Principal[t] = Pagamento_Contrato[t] - Juros_Pago[t]`

Se “Não (1ª parcela)” na carência:

* No primeiro período pós-carência, somar `Juros_Acumulado` ao pagamento do contrato.

#### 7.6.2 SAC (após carência)

* Amortização constante do principal: `A = P_amort / M`
* Em períodos pós-carência:

  * `Amortizacao_Principal[t] = A`
  * `Juros_Pago[t] = Saldo_Inicial[t] * i`
  * `Pagamento_Contrato[t] = A + Juros_Pago[t]`

Se “Não (1ª parcela)” na carência:

* No primeiro período pós-carência, somar `Juros_Acumulado` ao pagamento do contrato.

#### 7.6.3 No vencimento (balloon)

* `Amortizacao_Principal[t] = 0` para `t < N`
* `Amortizacao_Principal[N] = Saldo_Inicial[N]` (principal integral)
* Juros conforme “Amortização dos juros” (mensal vs no vencimento).

### 7.7 Atualização de saldo

* `Saldo_Final[t] = Saldo_Inicial[t] + Principal_Capitalizado[t] - Amortizacao_Principal[t]`
* `Saldo_Inicial[t+1] = Saldo_Final[t]`

> Onde `Principal_Capitalizado[t]` é diferente de zero apenas no caso “Não (saldo devedor)” durante carência.

### 7.8 Montagem dos fluxos do tomador

* `Fluxo_CET[0] = +VL - Custos_A_Parte_Em_t0_Que_EntramNoCET`

* Para `t=1..N`:

  * `Fluxo_CET[t] = -Pagamento_Contrato[t] - Custos_A_Parte[t]_Que_EntramNoCET`

* `Fluxo_Econômico[0] = +VL - Custos_A_Parte_Em_t0 (todos, entra e não entra CET)`

* Para `t=1..N`:

  * `Fluxo_Econômico[t] = -Pagamento_Contrato[t] - Custos_A_Parte[t] (todos)`

> Custos “Financiados” e “Descontados” impactam P0 e/ou VL conforme seção 7.3, e não aparecem como “saída à parte” (pois já estão refletidos no principal ou no líquido alvo).

---

## 8) Saídas (outputs)

### 8.1 Tabela comparativa (Resumo A vs B)

O simulador deve produzir uma tabela com, no mínimo, os seguintes campos por cenário:

* Modalidade
* Valor líquido a receber (VL)
* IOF (linha de custo)
* Valor financiado/contratado (P0)
* Indexador
* Taxa de referência (am / aa)
* Spread (am / aa)
* CET (am / aa / total do período) *(calculado)*
* Prazo (meses)
* Data desembolso/contratação
* Data primeira parcela
* Data última parcela/vencimento
* Forma de pagamento (Price / SAC / No vencimento)
* Amortização do principal (mensal / trimestral / semestral / no vencimento)
* Amortização dos juros (mensal / trimestral / semestral / no vencimento)
* Parcela 1
* Parcela média (estimada)
* Pagamento médio mensal
* Juros total a pagar
* Total a pagar (principal + juros)
* Custo total da operação (R$)
* Custo total da operação (%)
* Custo total econômico (R$)
* Custo total econômico (%)

### 8.2 Definições dos principais indicadores (sem glossário)

* **Valor financiado/contratado (P0):** conforme seção 7.3
* **Parcela 1:** `Pagamento_Contrato[t*]` do primeiro período `t*` com `Pagamento_Contrato[t] > 0`
* **Parcela média (estimada):** média simples de `Pagamento_Contrato[t]` considerando apenas períodos com `Pagamento_Contrato[t] > 0`
* **Pagamento médio mensal:** `Custo total econômico (R$) / N`
* **Juros total a pagar:** soma de `Juros_Pago[t]` e, quando aplicável, juros pagos como lump‑sum (ex.: “Não (1ª parcela)”)
* **Total a pagar:** soma de `Pagamento_Contrato[t]` para `t=1..N`
* **Custo total da operação (R$):** (juros total + custos do crédito que entram no CET, sejam financiados/descontados/à parte) — operacionalmente, pode ser derivado do fluxo/juros + custos marcados `Entra no CET = Sim`.
* **Custo total econômico (R$):** custo total da operação + custos marcados `Entra no CET = Não`.

---

## 9) Casos de teste (a preencher)

> Esta seção será preenchida com 2–3 casos completos (inputs A/B) e verificações‑chave para validação.

* **Caso 01:** PRICE sem carência; IOF financiado; TAC descontada; Seguro à parte mensal.
* **Caso 02:** SAC com carência e juros capitalizados; custos externos (não entram no CET).

---

## 10) Glossário

> Este glossário define os campos e conceitos usados na V1. Quando houver fórmula, ela é descrita no próprio item. As convenções de períodos regulares e IRR estão na seção 6.

### 10.1 Conceitos gerais

* **Cenário (A/B)**: conjunto completo e independente de parâmetros e custos para uma simulação. O simulador sempre compara dois cenários.
* **Período (t)**: índice inteiro do cronograma, onde `t = 0..N`.

  * `t=0`: desembolso/contratação.
  * `t=1..N`: períodos mensais regulares.
* **Prazo (N)**: quantidade total de meses do contrato (inteiro ≥ 1). Define o último período do cronograma.
* **Convenção de sinais (tomador)**:

  * Entrada de caixa (recebimento) = **positivo**.
  * Saída de caixa (pagamentos/custos) = **negativo**.

### 10.2 Campos do contrato (inputs)

* **Modalidade**: rótulo descritivo do tipo de crédito (ex.: capital de giro, home equity, colateralizado). Campo informativo.

* **Indexador**: referência textual do indexador (ex.: CDI, IPCA). Na V1, é **informativo**; a taxa efetiva usada no cálculo vem dos campos numéricos de taxa de referência e spread.

* **Taxa de referência (am)**: taxa mensal (decimal) referente ao indexador/referência do banco para o período. Ex.: 1,10% a.m.

* **Spread (am)**: taxa mensal (decimal) adicionada à taxa de referência.

* **Taxa total (am)**: taxa mensal total do contrato por período, calculada como:

  * `i = taxa_ref_am + spread_am`

* **Data desembolso/contratação**: data informativa do desembolso. Na V1 não altera cálculos (períodos são regulares).

* **Data primeira parcela**: data informativa do primeiro vencimento. Na V1 não altera cálculos.

* **Data última parcela/vencimento**: data informativa do último vencimento. Na V1 não altera cálculos.

* **Valor líquido a receber (VL)**: valor alvo (líquido) que o tomador deseja receber no `t=0`. Na V1, este valor é tratado como a **entrada principal de caixa** no fluxo, antes de custos “à parte” pagos à vista.

* **Carência (k)**: número de meses iniciais sem amortização de principal. Para `t=1..k`, `Amortizacao_Principal[t]=0`.

* **Juros na carência**: regra de pagamento/acúmulo dos juros durante a carência:

  * **Sim (mensal)**: juros calculados são pagos periodicamente durante a carência.
  * **Não (1ª parcela)**: juros são acumulados durante a carência e pagos de uma vez no primeiro período pós‑carência.
  * **Não (saldo devedor)**: juros não pagos durante a carência são capitalizados (incorporados ao saldo), gerando juros sobre juros a partir daí.

* **Forma de pagamento**:

  * **PRICE**: prestações do contrato constantes após a carência (salvo ajustes por juros acumulados, se aplicável).
  * **SAC**: amortização do principal constante após a carência (prestação decrescente).
  * **No vencimento (balloon)**: principal pago integralmente no último período; juros podem ser pagos periodicamente ou no vencimento conforme regra adotada.

* **Amortização do principal** e **Amortização dos juros**: parâmetros para frequência (mensal/trimestral/semestral/no vencimento). Na V1, a base do motor é mensal (`t=1..N`); frequências diferentes podem ser implementadas por “pagamentos em períodos selecionados”, mas não são o foco principal da V1.

### 10.3 Custos (inputs)

* **Itens de custo (fixos)**: cada cenário possui quatro linhas:

  * **IOF** (imposto)
  * **TAC** (tarifa)
  * **Seguro**
  * **Outro** (nome livre)

* **Valor do custo**: valor **por ocorrência**, definido por Recorrência:

  * `Recorrência = À vista` → valor único (uma ocorrência)
  * `Recorrência = Mensal` → valor por mês (cada mês)
  * `Recorrência = Anual` → valor por ano (cada ocorrência anual)

* **Tipo do custo**:

  * **Financiado**: custo incorporado ao principal no `t=0`. Impacta o valor financiado/contratado.
  * **Descontado**: custo que, na prática, reduziria o líquido no desembolso; na V1 ele é tratado como custo que exige principal adicional para manter `VL` líquido (ver P0).
  * **À parte**: custo pago fora do principal, como saída de caixa nas ocorrências definidas pela Recorrência.

* **Recorrência do custo**:

  * **À vista**: ocorre em `t=0`.
  * **Mensal**: ocorre em `t=1..N`.
  * **Anual**: ocorre em `t = 1, 13, 25, 37, ...` (até `≤ N`).

* **Entra no CET**:

  * **Sim**: o custo entra no fluxo usado para cálculo do CET (Fluxo_CET).
  * **Não**: o custo não entra no fluxo do CET; entra apenas no custo total econômico (Fluxo_Econômico).

* **Linha ignorada**: se `Valor = 0`, a linha é desconsiderada.

### 10.4 Variáveis e séries do motor (cálculo)

* **CF0 (Custos financiados em t=0)**: soma dos custos com `Tipo=Financiado` e ocorrência em `t=0`.

* **CD0 (Custos descontados em t=0)**: soma dos custos com `Tipo=Descontado` e ocorrência em `t=0`.

* **Valor financiado/contratado (P0)**: principal contratado inicial no `t=0`, calculado como:

  * `P0 = VL + CD0 + CF0`

* **Saldo inicial (Saldo_Inicial[t])**: saldo devedor no início do período `t`.

  * `Saldo_Inicial[1] = P0` (antes de qualquer pagamento), considerando que `t=0` estabelece o principal.

* **Saldo final (Saldo_Final[t])**: saldo ao final do período `t`, após juros capitalizados (se houver) e amortização do principal.

* **Taxa mensal do contrato (i)**: `i = taxa_total_am`.

* **Juros calculado (Juros_Calculado[t])**: juros do período calculados sobre o saldo inicial:

  * `Juros_Calculado[t] = Saldo_Inicial[t] * i`

* **Juros pago (Juros_Pago[t])**: parcela de juros efetivamente paga no período, definida pelas regras de carência e forma de pagamento.

* **Juros acumulado (Juros_Acumulado)**: somatório de juros calculados na carência quando a opção é **Não (1ª parcela)**. Esse montante é pago no primeiro período pós‑carência.

* **Principal capitalizado (Principal_Capitalizado[t])**: montante de juros incorporado ao saldo (apenas quando a opção é **Não (saldo devedor)**), tipicamente durante a carência.

* **Amortização do principal (Amortizacao_Principal[t])**: parcela do pagamento que reduz o principal.

* **Pagamento do contrato (Pagamento_Contrato[t])**: pagamento contratual (sem custos à parte) no período:

  * `Pagamento_Contrato[t] = Juros_Pago[t] + Amortizacao_Principal[t]`

* **M (períodos de amortização)**: número de períodos que efetivamente amortizam o principal, em geral `M = N - k`.

* **PMT (PRICE)**: prestação base constante após carência (parcela do contrato). Calculada pela fórmula de prestação de anuidade (taxa i e principal no início da amortização).

* **A (SAC)**: amortização constante do principal no SAC:

  * `A = P_amort / M`
    onde `P_amort` é o principal no início da fase de amortização.

### 10.5 Fluxos e CET

* **Fluxo_CET[t]**: fluxo do tomador usado para cálculo de CET via IRR. Considera:

  * Entrada `+VL` no `t=0`.
  * Saídas por `Pagamento_Contrato[t]` e por custos `À parte` com `Entra no CET = Sim`, nas ocorrências definidas.

* **Fluxo_Econômico[t]**: fluxo do tomador para cálculo de custo econômico. Considera:

  * Entrada `+VL` no `t=0`.
  * Saídas por `Pagamento_Contrato[t]` e por custos `À parte` (todos), inclusive `Entra no CET = Não`.

* **IRR**: taxa interna de retorno do fluxo por períodos regulares. Na V1, o CET é calculado como a taxa periódica `r` tal que o valor presente líquido do **Fluxo_CET** seja zero.

* **CET (am)**: taxa periódica mensal calculada por **IRR(Fluxo_CET)**.

* **CET (aa)**: conversão para taxa anual efetiva:

  * `CET_aa = (1 + CET_am)^12 - 1`

* **CET (total do período)**: conversão para N meses:

  * `CET_total = (1 + CET_am)^N - 1`

### 10.6 Saídas executivas (outputs)

* **Parcela 1**: `Pagamento_Contrato[t*]` do primeiro período `t*` em que `Pagamento_Contrato[t] > 0`.

* **Parcela média (estimada)**: média simples de `Pagamento_Contrato[t]` considerando apenas períodos com `Pagamento_Contrato[t] > 0`.

* **Pagamento médio mensal**: indicador de esforço médio mensal:

  * `Pagamento_medio_mensal = Custo_total_economico_R$ / N`

* **Juros total a pagar**: soma de todos os juros efetivamente pagos ao longo do cronograma (inclui eventual pagamento lump‑sum de juros acumulados na opção **Não (1ª parcela)**).

* **Total a pagar (principal + juros)**: soma de `Pagamento_Contrato[t]` para `t=1..N`.

* **Custo total da operação (R$)**: custo total associado ao crédito e que entra no CET (juros + custos marcados `Entra no CET = Sim`, independentemente de como são pagos).

* **Custo total da operação (%)**: custo total da operação em relação ao valor líquido a receber:

  * `Custo_total_operacao_% = Custo_total_operacao_R$ / VL`

* **Custo total econômico (R$)**: custo total de desembolsos do tomador relacionados ao crédito, incluindo itens que **não** entram no CET (custos com `Entra no CET = Não`).

* **Custo total econômico (%)**: custo total econômico em relação ao valor líquido a receber:

  * `Custo_total_economico_% = Custo_total_economico_R$ / VL`

### 10.7 Notas de simplificação da V1

* Períodos são mensais regulares (sem ajuste por dia útil/feriados). Isso pode gerar divergência marginal vs propostas com datas reais.
* O CET calculado é derivado do fluxo do tomador (Fluxo_CET) por IRR.

---

## 11) Critérios de aceite

> Critérios testáveis para considerar a V1 “aceita”. Devem ser avaliados separadamente para **Cenário A** e **Cenário B**, e depois na **tabela comparativa A vs B**.

### 11.1 Critérios funcionais (inputs e validações)

**CA‑F01 — Estrutura de cenários**
O simulador deve aceitar e processar dois conjuntos completos e independentes de inputs: **Cenário A** e **Cenário B**.

**CA‑F02 — Custos: linhas fixas e ignorar valor zero**
Cada cenário deve possuir exatamente 4 linhas de custo (IOF, TAC, Seguro, Outro). Linhas com `Valor = 0` devem ser ignoradas em todos os cálculos e saídas.

**CA‑F03 — Validação Tipo × Recorrência (bloqueio ou autoajuste com aviso)**
O simulador deve impedir (ou corrigir e avisar) combinações inválidas:

* `Tipo = Financiado` → `Recorrência` deve ser **À vista**
* `Tipo = Descontado` → `Recorrência` deve ser **À vista**
* `Tipo = À parte` → `Recorrência` pode ser **À vista**, **Mensal** ou **Anual**

**CA‑F04 — Valor por ocorrência**
O campo `Valor` deve ser interpretado como **valor por ocorrência**, conforme Recorrência:

* À vista: valor único
* Mensal: valor por mês
* Anual: valor por ano (na ocorrência anual)

**CA‑F05 — Ocorrências de recorrência**
O simulador deve aplicar a regra de ocorrência por período:

* À vista → `t=0`
* Mensal → `t=1..N`
* Anual → `t = 1, 13, 25, 37, ...` (≤ N)

**CA‑F06 — Carência dentro do intervalo**
Se `Carência = k`, o simulador deve validar `0 ≤ k ≤ N`. Se violado, deve bloquear o cálculo e sinalizar erro.

---

### 11.2 Critérios de cálculo (motor e consistência interna)

**CA‑C01 — Cálculo de P0 (valor financiado/contratado)**
Para cada cenário, o simulador deve calcular:

* `P0 = VL + CD0 + CF0`
  onde `VL` é o valor líquido a receber, `CD0` soma de custos descontados em `t=0` e `CF0` soma de custos financiados em `t=0`.

**CA‑C02 — Juros por período**
Para todo período `t=1..N`, o simulador deve calcular juros do período como:

* `Juros_Calculado[t] = Saldo_Inicial[t] * i`
  onde `i = taxa_total_am`.

**CA‑C03 — Regras de carência (três opções)**
Se `Carência = k`:

* Para `t=1..k`, `Amortizacao_Principal[t] = 0`.
* Comportamento dos juros na carência deve obedecer:

  * **Sim (mensal):** `Juros_Pago[t] = Juros_Calculado[t]`
  * **Não (1ª parcela):** `Juros_Pago[t] = 0` durante carência e os juros acumulados devem ser pagos no **primeiro período pós‑carência**
  * **Não (saldo devedor):** `Juros_Pago[t] = 0` durante carência e `Juros_Calculado[t]` deve ser capitalizado no saldo (juros sobre juros a partir daí)

**CA‑C04 — Atualização do saldo**
Em todo período, o simulador deve manter consistência:

* `Saldo_Final[t] = Saldo_Inicial[t] + Principal_Capitalizado[t] - Amortizacao_Principal[t]`
* `Saldo_Inicial[t+1] = Saldo_Final[t]`

**CA‑C05 — Pagamento do contrato**
Para todo período, `Pagamento_Contrato[t]` deve satisfazer:

* `Pagamento_Contrato[t] = Juros_Pago[t] + Amortizacao_Principal[t]`

**CA‑C06 — PRICE pós‑carência (consistência)**
Após a carência, em PRICE, o simulador deve produzir prestações constantes (salvo o ajuste do pagamento lump‑sum de juros acumulados, se aplicável). Para `t > k`, deve valer:

* `Pagamento_Contrato[t]` constante (exceto no primeiro pós‑carência quando houver juros acumulados)

**CA‑C07 — SAC pós‑carência (consistência)**
Após a carência, em SAC, a amortização do principal deve ser constante para `t > k`:

* `Amortizacao_Principal[t]` constante
* `Pagamento_Contrato[t]` decrescente ao longo do tempo (com juros diminuindo)

**CA‑C08 — No vencimento (balloon)**
No modo “No vencimento”, o simulador deve garantir:

* principal pago integralmente em `t=N` (amortização do principal concentrada no último período)
* antes disso, amortização do principal zero

---

### 11.3 Critérios de fluxos e CET

**CA‑T01 — Construção do Fluxo_CET**
Para cada cenário, o simulador deve construir `Fluxo_CET[t]` com:

* `Fluxo_CET[0] = +VL − (custos “À parte” em t=0 com Entra no CET = Sim)`
* Para `t=1..N`:

  * `Fluxo_CET[t] = −Pagamento_Contrato[t] − (custos “À parte” em t com Entra no CET = Sim)`

**CA‑T02 — Construção do Fluxo_Econômico**
Para cada cenário, o simulador deve construir `Fluxo_Econômico[t]` com:

* `Fluxo_Econômico[0] = +VL − (todos os custos “À parte” em t=0)`
* Para `t=1..N`:

  * `Fluxo_Econômico[t] = −Pagamento_Contrato[t] − (todos os custos “À parte” em t)`

**CA‑T03 — Entra no CET (efeito obrigatório)**
Alterar `Entra no CET` de um custo de **Sim → Não** deve:

* alterar `Fluxo_CET` (removendo esse custo) e, portanto, alterar o CET calculado;
* manter esse custo em `Fluxo_Econômico`.

**CA‑T04 — CET por IRR (períodos regulares)**
O simulador deve calcular `CET_am` como `IRR(Fluxo_CET)`. Em seguida:

* `CET_aa = (1 + CET_am)^12 − 1`
* `CET_total = (1 + CET_am)^N − 1`

**CA‑T05 — Nota de limitação V1 (obrigatória)**
A seção “Regras e Convenções Configuradas” deve conter a nota de que a V1 usa períodos regulares sem ajuste por dias úteis/feriados e pode divergir marginalmente de propostas com datas reais.

---

### 11.4 Critérios das saídas (tabela comparativa)

**CA‑S01 — Tabela comparativa completa**
A saída deve conter, para cada cenário, todos os campos listados na seção 8.1.

**CA‑S02 — Parcela 1**
`Parcela 1` deve ser igual a `Pagamento_Contrato[t*]` do primeiro período `t*` em que `Pagamento_Contrato[t] > 0`.

**CA‑S03 — Parcela média (estimada)**
Deve ser a média simples de `Pagamento_Contrato[t]` considerando apenas períodos com `Pagamento_Contrato[t] > 0`.

**CA‑S04 — Pagamento médio mensal**
Deve ser calculado como:

* `Pagamento_medio_mensal = Custo_total_economico_R$ / N`

**CA‑S05 — Total a pagar**
Deve ser a soma de `Pagamento_Contrato[t]` para `t=1..N`.

**CA‑S06 — Juros total a pagar**
Deve ser a soma de todos os juros efetivamente pagos ao longo do cronograma, incluindo o eventual pagamento lump‑sum de juros acumulados na opção “Não (1ª parcela)”.

**CA‑S07 — Custo total da operação vs econômico**

* `Custo total da operação (R$)` deve incluir juros + custos com `Entra no CET = Sim`.
* `Custo total econômico (R$)` deve incluir também custos com `Entra no CET = Não`.

---

### 11.5 Critérios de consistência numérica e tolerâncias

**CA‑N01 — Consistência de somatórios**

* `Total a pagar` deve ser igual (ou dentro de tolerância) à soma dos `Pagamento_Contrato[t]`.

**CA‑N02 — Tolerância de arredondamento**
A implementação deve adotar uma tolerância para comparações devido a arredondamentos. Recomenda‑se:

* Valores em R$: tolerância absoluta ≤ **R$ 0,05** por soma/checagem
* Taxas: tolerância absoluta ≤ **0,0001** (0,01 p.p.)

**CA‑N03 — Robustez mínima (sensibilidade)**
O simulador deve reagir de forma coerente a alterações simples:

* aumentar um custo marcado `Entra no CET = Sim` deve aumentar o CET calculado (mantidas demais premissas);
* aumentar um custo marcado `Entra no CET = Não` não deve alterar CET, mas deve aumentar custo econômico;
* aumentar a taxa total (am) deve aumentar CET e aumentar custo total.

---

### 11.6 Critérios de usabilidade mínima (V1)

**CA‑U01 — Preenchimento A e B**
O usuário deve conseguir preencher inputs de A e B sem ambiguidade, com validações para combinações inválidas e campos obrigatórios mínimos (VL, prazo, taxa, forma de pagamento).

**CA‑U02 — Saída legível**
A tabela comparativa deve ser exibida de forma organizada e permitir leitura imediata dos principais números (VL, P0, CET, parcela 1, total a pagar, custos totais).

---

## 12) Changelog

* **v1.0 (2026‑02‑12):** primeira versão da especificação funcional e regras de negócio (sem glossário e sem critérios de aceite).
