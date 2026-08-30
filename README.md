#  Previsão de Evasão de Clientes (Churn Prediction)

##  O Problema de Negócio
O *Churn* (evasão de clientes) é um dos maiores desafios para empresas que operam no modelo de assinaturas. Adquirir um novo cliente é significativamente mais caro do que reter um atual. Este projeto visa desenvolver um modelo de Machine Learning capaz de prever a probabilidade de um cliente cancelar seu serviço, permitindo que a empresa tome ações proativas para reter receita.

O projeto foi estruturado com foco não apenas na acurácia técnica, mas também na tradução de métricas de dados em **planos de ação e impacto financeiro real** para a organização.

##  Tecnologias e Ferramentas Utilizadas
* **Linguagem:** Python
* **Manipulação de Dados:** Pandas, NumPy
* **Visualização de Dados:** Seaborn, Matplotlib, Plotly
* **Machine Learning:** Scikit-Learn (Random Forest, RandomizedSearchCV, Validação Cruzada K-Fold)

## Metodologia Aplicada
O desenvolvimento do projeto seguiu as principais etapas do ciclo de vida de dados:
1. **Coleta e Limpeza:** Tratamento de valores ausentes na coluna financeira (`Total`) e remoção de atributos sem poder preditivo (`ID`).
2. **Análise Exploratória (EDA):** Verificação do desbalanceamento da variável alvo e análise do impacto de features (como tempo de contrato e custos) na taxa de evasão.
3. **Engenharia de Variáveis (Feature Engineering):** Transformação de variáveis categóricas via *One-Hot Encoding* utilizando a função `pd.get_dummies()`.
4. **Modelagem Base:** Treinamento de um classificador **Random Forest** com `class_weight='balanced'` para compensar o desbalanceamento das classes.
5. **Otimização (Tuning) e Validação Cruzada:** Busca dos melhores hiperparâmetros com `RandomizedSearchCV` visando a métrica *ROC-AUC*, garantindo que o modelo não sofresse de *overfitting* em dobras desconhecidas dos dados.

##  Principais Descobertas (Insights de Negócio)
Através da extração de *Feature Importance* do algoritmo, identificamos os três principais direcionadores de Churn:
* **Tempo de Contrato (`MesesDeContrato`):** Os primeiros meses de vida do cliente representam uma zona de alto risco. A empresa sofre mais evasão por falhas de fidelização inicial do que por atrito de clientes de longa data.
* **Custo Mensal (`ContasMensais`):** Faturas mais elevadas geram maior sensibilidade. Clientes frequentemente reavaliam o custo-benefício de planos "Premium".
* **Adesão a Serviços de Valor Agregado:** A ausência de serviços periféricos, como "Suporte Técnico" e "Segurança Online", acelera a decisão de saída.

##  Plano de Ação Recomendado
* **Onboarding Estratégico:** Priorizar os esforços das equipes de *Customer Success* nos primeiros 6 meses do cliente.
* **Migração de Planos:** Oferta de campanhas proativas de descontos para que clientes de planos de renovação mensal assinem contratos anuais.
* **Estimativa de Retenção (ROI):** Em um cenário onde a empresa perca em média 1.000 clientes ao mês (pagando R$ 70 mensais), agir preventivamente com base na lista de clientes de alto risco apontada por este modelo pode salvar milhares de reais. Reter apenas 20% do churn esperado significa uma **economia de R$ 168.000,00 anuais no fluxo de caixa recorrente (MRR)**.

##  Como Executar o Projeto
1. Clone este repositório para o seu ambiente local:
   ```bash
   git clone [https://github.com/seu-usuario/churn-prediction.git](https://github.com/Golem8411/TelecomX2.git)
