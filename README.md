# Previsão de Risco de Crédito (Projeto Final - Python & Dados)

## Descrição do Problema de Negócio
Uma instituição financeira precisa mitigar o risco de inadimplência em sua carteira. O objetivo deste projeto é prever se um cliente vai dar calote (Target = 1) ou pagar o empréstimo normalmente (Target = 0). O foco é minimizar os **Falsos Negativos**, erro em que o banco aprova um empréstimo ruim e perde o capital integral.

## Dicionário de Dados
* `person_age`: Idade do cliente (anos)
* `person_income`: Renda anual
* `person_emp_length`: Tempo de emprego (anos)
* `loan_amnt`: Valor total do empréstimo solicitado
* `loan_int_rate`: Taxa de juros do empréstimo
* `loan_status`: (Alvo) 1 = Calote, 0 = Empréstimo Pago
* **`comprometimento_renda`**: (Nova Variável) Porcentagem da renda comprometida com o empréstimo [(loan_amnt / person_income) * 100].

## Como Instalar e Rodar o Projeto
1. Clone o repositório: `git clone https://github.com/CrisAvilaz/projeto_risco_credor`
2. Crie um ambiente virtual: `python -m venv venv`
3. Ative o ambiente: `source venv/bin/activate` (Linux/Mac) ou `venv\Scripts\activate` (Windows)
4. Instale as dependências: `pip install -r requirements.txt`
   *(As bibliotecas principais são: pandas, numpy, scikit-learn, imbalanced-learn, matplotlib, seaborn)*
5. Execute o Jupyter Notebook `projeto_final.ipynb` para visualizar as análises.

## Resumo Executivo para a Diretoria
* **Insights da EDA:** Identificamos que a grande maioria dos clientes pagam seus empréstimos, o que exigiu técnicas de reamostragem (SMOTE). Constatamos uma forte relação visual entre juros altos e inadimplência.
* **Overfitting Controlado:** A Árvore de Decisão se mostrou propensa a "decorar" os dados se sua profundidade não fosse podada (limitada a 7 níveis).
* **Veredito:** O modelo escolhido para produção foi a **Árvore de Decisão**, pois lidou melhor com variáveis assimétricas sem necessidade de escalonamento e entregou uma taxa de captura de inadimplentes financeiramente mais segura para o caixa do banco.