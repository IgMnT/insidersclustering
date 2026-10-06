# Programa de Fidelidade Insiders — Clusterização de Clientes

Segmentação de clientes de um e-commerce com aprendizado não supervisionado, para selecionar quem entra no programa de fidelidade "Insiders" e orientar ações de marketing para cada grupo.

## Problema de negócio

A All in One Place, um e-commerce do Reino Unido que vende produtos de várias marcas, quer lançar um programa de fidelidade para seus clientes mais valiosos, o **Insiders**. O time de marketing precisa de uma lista de elegíveis e de respostas para perguntas como:

- Quem são as pessoas elegíveis ao programa?
- Quantos clientes farão parte do grupo?
- Quais as principais características desses clientes?
- Qual a porcentagem do faturamento que vem deles?

## Resultados

O modelo final separou 5.695 clientes em 8 grupos. O grupo **Insiders** se destaca em todas as métricas de valor:

| Métrica | Insiders | Segundo melhor grupo |
|---|---|---|
| Clientes | 1.302 (22,9% da base) | 415 (7,3%) |
| Faturamento médio por cliente | £ 4.533 | £ 1.824 |
| Recência média | 22 dias | 36 dias |
| **Participação no faturamento total** | **~58%** | 7,5% |

- **Menos de um quarto dos clientes gera mais da metade do faturamento.** Esse é o grupo-alvo do programa.
- Os demais grupos recebem perfis próprios (alto volume de produtos, compradores recentes, clientes com muitas devoluções, clientes inativos), cada um com uma ação sugerida: reativação, upsell ou redução de devoluções.
- O resultado é gravado em banco de dados (tabela `insiders`) para consumo direto pelo time de negócio.

## Estratégia da solução

1. **Descrição e limpeza:** remoção de registros sem cliente, preços inválidos e códigos de produto que não são vendas (frete, ajustes).
2. **Feature engineering no nível do cliente:** faturamento bruto, recência, frequência, quantidade de produtos e de devoluções (base RFM).
3. **Estudo do espaço:** PCA, UMAP, t-SNE e embedding baseado em árvores, para encontrar uma representação em que os grupos se separem melhor.
4. **Ajuste de hiperparâmetros:** K-Means, GMM e clusterização hierárquica testados de 2 a 24 grupos, comparados pelo Silhouette Score em cada espaço.
5. **Modelo final:** GMM com 8 componentes sobre o embedding baseado em árvores (Silhouette Score 0,28).
6. **Análise de clusters e respostas de negócio**, seguida da gravação dos resultados em banco.

## Estrutura

```
├── notebooks/insiders_clustering.ipynb   # ciclo completo, da limpeza ao deploy
└── data/                                 # dataset (não versionado)
```

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook notebooks/insiders_clustering.ipynb
```

**Dados:** [High Value Customers Identification — Kaggle](https://www.kaggle.com/datasets/vik2012kvs/high-value-customers-identification). Salve como `data/Ecommerce.csv`.

## Próximos passos

- Automatizar a execução periódica do modelo para atualizar a lista de Insiders.
- Dashboard com a evolução de cada grupo ao longo do tempo.
- Medir o impacto do programa com teste A/B (faturamento e retenção dos Insiders contra um grupo de controle).

## Tecnologias

Python · pandas · scikit-learn · UMAP · t-SNE · Gaussian Mixture · SQLAlchemy · SQLite

---

Projeto desenvolvido na Formação Cientista de Dados da Comunidade DS.
