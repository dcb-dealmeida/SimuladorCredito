# Walkthrough - Correções Balloon, Médias e UX (Tooltips)

Esta atualização introduz correções no motor de cálculo para cenários com pagamento no vencimento e melhorias analíticas e de interface na seção de resultados.

## 1. Correção: Balloon + Juros no Vencimento (Maturity)
Havia um erro conceitual no último período (`t = N`) de contratos da modalidade **BALLOON** com **Juros no Vencimento** (MATURITY). O sistema estava apenas capitalizando o juros correspondente ao mês, mas deixando um saldo final residual.
- **Solução implementada**: O `CreditEngine` foi ajustado de forma que, para os períodos anteriores ao vencimento (`t < N`), os juros continuam apenas sendo capitalizados ao principal. Porém, no último período (`t === N`), a amortização agora **absolve integralmente** o `saldoInicial` mais os juros capitalizados do último mês `principalCapitalizado`, garantindo que o `saldoFinal` seja perfeitamente zero e todo o principal+juros acumulado seja cobrado no último pagamento.

## 2. Aprimoramento das Métricas de Pagamento
Para melhorar a legibilidade do painel de resumo, o conceito de 'Pagamento Médio' foi desmembrado:
- **Pagamento Médio (todos os meses)**: Matêm o cálculo anterior (Soma Total / Total de Meses).
- **Parcela Média (meses com pagamento)**: Nova métrica. Calcula a média divisória **apenas sobre os meses onde houve efetivo pagamento de caixa** (fluxo > 0). Útil para contratos Balloon onde a maioria dos meses possui caixa zero.
- **Custo Econômico Médio Mensal (R$)**: Nova métrica analítica de custo econômico distribuída de forma linear pelo prazo.

## 3. Tooltips Informativos (ⓘ)
As tabelas de cronograma agora contam com botões interativos de ajuda `ⓘ` no cabeçalho.
- **UX Adaptativa**: Suporta `hover` ou `focus` em computadores desktop e comandos de toque (taps) em dispositivos móveis.
- Adicionadas definições precisas para cada coluna financeira de acordo com a especificação de negócios (ex: *Juros Acum.*, *S. Inicial*, *Fluxos CET/Econômico*).

## 4. Filtro Temporais e Painel de Resumo por Colunas
A interface do simulador foi expandida para suportar análises refinadas de recortes de tempo.

- **Filtro Aplicável (Draft vs Applied)**: Agora o usuário preenche o início (t) e fim (t) desejado como um "rascunho" e aciona o botão **Aplicar** para efetivar a filtragem de dados. É possível restaurar o range usando o **Limpar**.
- **Painel Resumo (12 Cards)**: Substituição do tema avermelhado por uma paleta limpa e neutra. O painel exibe **12 cards responsivos**, correspondendo a exatamente **cada coluna de dados da tabela**.
- O resumo de totais do período é re-calculado considerando estritamente o período visível. Por exemplo:
  - Os agregados reativos de *Pagamento*, *Juros*, e *Amortização* computam estritamente o período contratual (`t >= 1`).
  - O painel injeta uma fina faixa de acento dinâmico combinando com a cor da aba ativa (Azul para Cenário A, Verde para Cenário B).
