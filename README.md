# Detecção de Fraude em Cartões de Crédito

### 1. O Problema e o Desbalanceamento
Este projeto aborda a detecção de fraudes em transações financeiras. O conjunto de dados é extremamente desbalanceado (apenas cerca de 0,17% das transações são fraudes). 
- **Por que o desbalanceamento muda a avaliação?** Usar a Métrica de Acurácia aqui é ilusório. Se um modelo simplesmente classificar todas as transações como 'normais', ele alcançará ~99,8% de acurácia, mas falhará em detectar qualquer fraude. Por isso, focamos em métricas como **Recall** (garantir que detectamos o máximo de fraudes possíveis), **Precision** (evitar alarmes falsos excessivos) e **F1-score**.

### 2. Preparação dos Dados
- O dataset é lido sob demanda diretamente do link público do TensorFlow para respeitar o limite de tamanho do GitHub.
- Aplicamos transformação logarítmica (`np.log1p`) na variável `Amount` para reduzir a assimetria dos valores de transação.
- Padronizamos as variáveis necessárias utilizando o `StandardScaler`.
- Separamos os dados em treino e teste mantendo a proporção das classes (estratificação).

### 3. Comparação de Modelos (Foco na Classe de Fraude)
- **Regressão Logística:** Apresentou Recall razoável (~0.64), mas com problemas de convergência.
- **Random Forest (com pesos balanceados):** Subiu o Recall para **0.76** e F1-score para **0.80**.
- **XGBoost (com scale_pos_weight=10):** Obteve o melhor desempenho geral, alcançando **Recall de 0.78** e **F1-score de 0.85**.

### 4. Limiar de Decisão e Explicabilidade (SHAP)
- **Ajuste de Threshold:** Testamos reduzir o limiar de decisão da Regressão Logística para `0.3`, o que aumentou o Recall para `0.68` (à custa de uma pequena perda de precisão).
- **SHAP (Análise de Importância):** O gráfico do SHAP revelou quais variáveis latentes (derivadas do PCA, como V14 e V4) possuem o maior peso empírico para que o modelo decida se uma transação é fraudulenta ou legítima.

### 5. Melhorias em Relação ao Pipeline Inicial
- Corrigimos o erro de sintaxe na importação inicial dos dados (inserção de aspas na URL).
- Corrigimos a modelagem dimensional que quebrava o `StandardScaler` (passando o formato bidimensional correto).
- Solucionamos a ausência da biblioteca `shap` no ambiente realizando a instalação e importação prévia sob demanda no início da célula.
