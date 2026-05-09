# Detecção de Fraude em Transações Ethereum
**Análise de Dados On-chain para Identificação de Comportamentos Maliciosos**

##  Objetivo do Projeto
Analisar o comportamento de carteiras na rede Ethereum para distinguir usuários legítimos de fraudadores, utilizando técnicas de Data Science e métricas de Web3.

## Tecnologias Utilizadas
* **Python** (Pandas, Numpy para manipulação)
* **Matplotlib/Seaborn** (Visualização de dados)
* **Dataset:** Ethereum Fraud Detection (Kaggle)

## Principais Insights (Data-Driven)
1. **Contas de Descarte:** Carteiras fraudulentas realizam 96% menos transações que contas normais, indicando uso temporário para lavagem ou dispersão de fundos.
2. **Conexões Limitadas:** Fraudadores interagem com um número muito menor de endereços únicos (média de 12 vs 35 das contas normais).
3. **Foco em Tokens:** A análise de correlação mostrou que movimentações de tokens ERC20 são indicadores mais sensíveis de fraude do que transações simples de ETH.

## Como Executar
1. Clone o repositório.
2. Instale as dependências: `pip install -r requirements.txt`.
3. Execute o notebook `analise_exploratoria.ipynb`.