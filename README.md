# Luís André Tavares da Silva

**Analista de Sistemas · Dados, Machine Learning e IA**
📍 Raposa – MA, Brasil · 🎓 Sistemas de Informação — IFMA

Sou Analista de Sistemas na **Distribuidora Global** (limpeza e descartáveis), onde cuido dos sistemas que sustentam a operação de uma distribuidora. No meu TCC, desenvolvi o **FSC-HMC**, uma estratégia de seleção de atributos para classificação hierárquica multirrótulo. Ela **reduziu em média 74% dos atributos** sem perda estatisticamente significativa de desempenho. Hoje meu foco é levar dados, ML e IA para problemas reais de negócio.

---

## 🔬 Projeto em destaque

### FSC-HMC: seleção de atributos sensível à correlação (TCC)

*Uma Estratégia de Seleção de Atributos Sensível à Correlação para Problemas de Classificação Hierárquica Multirrótulo*
IFMA, 2026 · Orientador: Prof. Me. Raimundo Osvaldo Vieira

- **Problema:** bases de classificação hierárquica multirrótulo (Gene Ontology) têm muitos atributos redundantes, o que aumenta o custo e pode piorar os modelos. O método anterior, FSF-HMC, avalia cada atributo isoladamente e não percebe essa redundância.
- **Solução:** uma estratégia de filtro em duas etapas:
  1. ranqueia os atributos por *Fisher Score* hierárquico (FSF-HMC) e mantém os que ficam acima da média;
  2. aplica um filtro de correlação de Pearson (|ρ| ≥ 0,9) que descarta, em cada par redundante, o atributo menos relevante.
- **Avaliação:** 10 bases de Gene Ontology e dois classificadores, Clus-HMC (árvores de agrupamento preditivo) e MHC-CNN (redes neurais competitivas). Métrica AUPRC, com teste de Wilcoxon (α = 0,05).
- **Resultados:**
  - 📉 Redução média de **~74%** dos atributos (mínimo de 62%, máximo de **86,25%** na base Spo).
  - ✅ Redução **significativamente maior** que a do FSF-HMC (Wilcoxon, p ≈ 0,008).
  - 🎯 AUPRC **estatisticamente equivalente** à base completa nos dois classificadores.
  - ⬆️ Ganhos pontuais: na base Expr, o Clus-HMC subiu de 0,473 para **0,487**; na base Pheno, o MHC-CNN subiu de 0,10 para **0,17**.

🔗 Código e resultados: [FSF-Corr](https://github.com/LuisAndree/FSF-Corr) · [FSC-HMC](https://github.com/LuisAndree/FSC-HMC)

---

## 🛠️ Tecnologias

**Dados e Machine Learning**
![Python](https://img.shields.io/badge/Python-000?style=for-the-badge&logo=python&logoColor=3670A0)
![Jupyter](https://img.shields.io/badge/Jupyter_/_Colab-000?style=for-the-badge&logo=jupyter&logoColor=F37626)
![Clus-HMC](https://img.shields.io/badge/Clus--HMC-000?style=for-the-badge)

Seleção de atributos · Classificação hierárquica multirrótulo · Redes neurais competitivas · Estatística (Pearson, Wilcoxon) · Visualização (*heatmaps*, *boxplots*)

**Outras linguagens**
![Java](https://img.shields.io/badge/Java-000?style=for-the-badge&logo=openjdk&logoColor=ED8B00)
![JavaScript](https://img.shields.io/badge/JavaScript-000?style=for-the-badge&logo=javascript&logoColor=F0DB4F)
![TypeScript](https://img.shields.io/badge/TypeScript-000?style=for-the-badge&logo=typescript&logoColor=3178C6)
![C](https://img.shields.io/badge/C-000?style=for-the-badge&logo=c&logoColor=00599C)

**Desenvolvimento e ferramentas**
![React](https://img.shields.io/badge/React-000?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-000?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E)
![Git](https://img.shields.io/badge/Git-000?style=for-the-badge&logo=git&logoColor=F05032)

### 📚 Aprendendo agora
SQL · pandas · scikit-learn · Power BI

---

## 🎯 Buscando

Oportunidades em **Análise de Dados**, **Machine Learning** e **IA**.

## 📫 Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-000?style=for-the-badge&logo=linkedin&logoColor=0A66C2)](https://www.linkedin.com/in/luis-andre-ts/)
[![E-mail](https://img.shields.io/badge/E--mail-000?style=for-the-badge&logo=gmail&logoColor=EA4335)](mailto:andre2016999@gmail.com)
