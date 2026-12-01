# Fatores Associados à Mortalidade de Lotes Avícolas

Análise estatística e modelo de regressão para identificar quais características do lote, do manejo e da alimentação estão associadas à mortalidade de aves em uma integração avícola.

## Visualizações principais

<p align="center">
  <img src="images/coeficientes_elastic_net.png" width="58%" alt="Maiores coeficientes do Elastic Net">
  <img src="images/real_vs_previsto.png" width="40%" alt="Mortalidade real versus prevista">
</p>

*À esquerda, as variáveis com maior peso no modelo. Peso ao abate e ração total aparecem com sinais opostos e magnitudes parecidas porque são muito correlacionadas entre si. À direita, mortalidade real × prevista no teste: o modelo acompanha a tendência, mas subestima os lotes com mortalidade muito alta.*

<p align="center"><img src="images/matriz_correlacao.png" width="70%" alt="Matriz de correlação"></p>

*Matriz de correlação: os blocos de peso semanal, mortalidade parcial e ração mostram a multicolinearidade tratada na seleção de variáveis.*

## Contexto e objetivo

A base reúne **5.813 lotes** e **40 variáveis**: características do galpão e do lote, evolução semanal do peso, mortalidade parcial por semana, consumo de ração por fase e variáveis categóricas como região, genética, origem e técnico responsável (já anonimizadas). A variável resposta é a **Mortalidade (%)** do lote.

Objetivo: *quais fatores mais influenciam a mortalidade, e quanto dela conseguimos explicar com as informações disponíveis?*

## Estrutura

```
notebooks/
├── 01_analise_exploratoria.ipynb    # estrutura, ausentes, correlação e VIF
├── 02_selecao_de_variaveis.ipynb    # ANOVA para variáveis categóricas e numéricas
└── 03_modelagem_elastic_net.ipynb   # Elastic Net com validação cruzada
resultados/                          # tabelas exportadas (ANOVA, coeficientes, exploratória)
data/README.md                       # a base não é publicada
```

## Metodologia

1. **Análise exploratória:** estrutura da base, valores ausentes (apenas 4 em `Peso Pintinho`), correlação com a mortalidade e multicolinearidade com **VIF**.
2. **Cuidado com vazamento:** as mortalidades parciais (`%Mort7` a `%Mort49`) têm correlação de até 0,87 com a variável resposta, porque já fazem parte dela. A seleção foi refeita **sem essas variáveis**, para que o modelo não "explique" a mortalidade com a própria mortalidade.
3. **Seleção de variáveis com ANOVA:** significância das variáveis categóricas (região, genética, origem, produtor etc.) e numéricas.
4. **Engenharia de variáveis:** datas transformadas em ano, mês, trimestre e duração do lote; categóricas convertidas em dummies; padronização.
5. **Modelagem:** `ElasticNetCV` (l1_ratio de 0,1 a 1,0 e 100 valores de alpha), com 70% treino e 30% teste.

## Resultados

Resultados **registrados na execução original**:

| Métrica | Valor |
|---|---:|
| R² (teste) | 0,336 |
| MAE (teste) | 1,50 ponto percentual |
| Melhor l1_ratio | 1,0 (equivalente a Lasso) |





- O modelo explica cerca de **um terço** da variação da mortalidade. É um resultado modesto, e esperado: boa parte da mortalidade depende de fatores que não estão na base (sanidade, clima, eventos no lote).
- O valor do projeto está na **interpretação dos fatores**: peso ao abate e consumo total de ração foram os coeficientes de maior magnitude, seguidos por duração do lote, sazonalidade (mês e trimestre de alojamento) e algumas origens, tipos de instalação e regiões.
- Como o melhor l1_ratio foi 1,0, a penalização zerou variáveis pouco informativas, o que ajuda a priorizar onde olhar.

## Limitações

- Associação não é causalidade: os coeficientes indicam relação, não efeito.
- Variáveis de peso e ração são muito correlacionadas entre si (VIF alto), o que torna a magnitude individual dos coeficientes instável.
- A base é de uma única integração e período; os resultados não se generalizam automaticamente.
- A base não é pública, então a execução depende do arquivo original.

## Como executar

```bash
git clone https://github.com/mgabrieladumont/mortalidade-lotes-avicolas.git
cd mortalidade-lotes-avicolas
pip install -r requirements.txt
```

Coloque `Base_Dados_Modelos_Mortalidade.xlsx` em `notebooks/` e execute os notebooks na ordem 01 → 02 → 03.

## Autoria

Trabalho final de disciplina do curso de Ciência de Dados e IA da PUC-SP.

- **Maria Gabriela Dumont** — desenvolvimento de todo o código: análise exploratória, seleção de variáveis e modelagem.
- **Giovanna Freitas e Beatriz Inoue** — integrantes do grupo.

## Tecnologias

Python · Pandas · NumPy · Matplotlib · Seaborn · Statsmodels (ANOVA, VIF) · Scikit-learn (ElasticNetCV)

---

**Projeto acadêmico — Bacharelado em Ciência de Dados e Inteligência Artificial | PUC-SP**  
Autora do repositório: [Maria Gabriela Dumont](https://www.linkedin.com/in/maria-gabriela-ferreira-santos-dumont)
