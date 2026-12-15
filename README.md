## Enrico Pacheco Sanchez

Estudante de Ciência de Computadores na FCUP, Porto. Termino em junho de 2027.
Estagiário de investigação no HumanISE / INESC TEC.

### Projetos

**[hallu-probe](https://github.com/EnricoPacheco/hallu-probe)**

Sondas lineares sobre os estados internos de um LLM, treinadas camada a camada
em TruthfulQA, para testar se afirmação fundamentada e afirmação inventada já
estão linearmente separadas antes do token sair. 790 perguntas, 1580 afirmações,
37 categorias. A divisão é por pergunta e por categoria porque a divisão por
linha vaza o prompt: 82,9% das linhas de teste tinham o seu prompt no treino. O
código de medição está testado ponta a ponta em ativações sintéticas. Nenhum
resultado sobre modelo real ainda.

**[KNN-AlgorithmAnalysis](https://github.com/EnricoPacheco/KNN-AlgorithmAnalysis)**

kNN e Local Outlier Factor implementados do zero, sem scikit-learn. Validação
cruzada de 10 folds em cerca de 50 datasets com ruído, k em 1, 3, 5 e 11,
Friedman e Wilcoxon. A variante adaptativa perdeu para o k fixo: o LOF marca
fronteira de decisão esparsa como ruído e alarga o k justamente onde era
precisão que fazia falta. Em grupo com [@egrigorio](https://github.com/egrigorio)
e [@mtsguerra](https://github.com/mtsguerra).

**Truco com aprendizagem por reforço**

MaskablePPO em self-play, backend em FastAPI, interface em SVG.

**Brasilião**

Jogo de trivia em que quanto mais rara a resposta, mais pontos vale.

### Contacto

[LinkedIn](https://www.linkedin.com/in/enrico-pacheco/) · enriquinho179@gmail.com
