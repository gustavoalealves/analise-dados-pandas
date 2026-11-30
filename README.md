# Análise de Dados com Pandas

Projeto de aprendizado em Python e Pandas, feito a partir de três bases de uma empresa de prestação de serviços (funcionários, clientes e serviços prestados). O objetivo foi praticar importação, tratamento, cruzamento e análise de dados.


## Perguntas respondidas

1. Qual o custo total mensal da folha salarial?
2. Qual o faturamento total da empresa?
3. Qual o percentual de funcionários que fecharam pelo menos um contrato?
4. Quantos contratos cada área fechou e quantos funcionários cada uma possui?
5. Qual o ticket médio mensal dos contratos?
6. Considerando o tamanho de cada área, quais são mais produtivas?
7. Quanto cada área faturou e qual sua participação no total?
8. Qual o ticket médio considerando só os clientes que tiveram serviço prestado?

## Principais resultados

| Indicador | Resultado |
|---|---|
| Folha salarial mensal | R$ 2.717.493,22 |
| Faturamento total | R$ 5.519.160,00 |
| Funcionários que fecharam contrato | 86,8% |
| Ticket médio mensal (todos os clientes) | R$ 2.502,56 |
| Ticket médio mensal (clientes com serviço prestado) | R$ 2.435,72 |

### Por área

| Área | Funcionários | Contratos | Contratos por funcionário | Faturamento | Participação | Faturamento por funcionário |
|---|---|---|---|---|---|---|
| Administrativo | 26 | 63 | 2,42 | R$ 1.527.750 | 27,7% | R$ 58.759,62 |
| Operações | 23 | 48 | 2,09 | R$ 1.142.730 | 20,7% | R$ 49.683,91 |
| Comercial | 26 | 44 | 1,69 | R$ 1.077.660 | 19,5% | R$ 41.448,46 |
| Financeiro | 18 | 42 | 2,33 | R$ 899.910 | 16,3% | R$ 49.995,00 |
| Logística | 21 | 40 | 1,90 | R$ 871.110 | 15,8% | R$ 41.481,43 |

## O que a análise mostrou

- **Olhar só o total de contratos engana.** A Logística parecia a área menos produtiva, mas era apenas uma das menores. Ao dividir pelo número de funcionários, quem fica por último é o Comercial.
- **O Administrativo se destaca** tanto em contratos quanto em faturamento por funcionário (cerca de R$ 58,8 mil), bem acima das demais áreas.
- **As duas métricas por funcionário apontam para o mesmo ranking**, o que dá mais confiança no resultado.
- **Comercial e Logística têm faturamento por funcionário praticamente igual**, então não dá para dizer que uma é melhor que a outra.
- **O Comercial** tem o mesmo número de funcionários que o Administrativo, mas fecha bem menos contratos. É um ponto que mereceria investigação.
- **O ticket médio quase não muda** ao considerar só os clientes com serviço prestado (diferença de cerca de 2,7%). Dos 320 clientes cadastrados, 236 tiveram serviço prestado.

## Tecnologias

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## O que foi praticado

- Importação de arquivos CSV e Excel
- Tratamento e manipulação de DataFrames
- Criação de novas colunas e indicadores
- Cruzamento de tabelas com `merge()`
- Agregações com `groupby()` e `value_counts()`
- Filtros com `isin()`
- Formatação de tabelas e visualização com gráficos de barras

## Estrutura do projeto

```
analise-dados-pandas/
├── dados/
│   ├── BaseServiçosPrestados.xlsx
│   ├── CadastroClientes.csv
│   └── CadastroFuncionarios.csv
├── analise.ipynb
└── README.md
```


## Limitações e próximos passos

Por ser um projeto inicial, a análise tem limitações que eu abordaria numa próxima versão:

- Comparar o custo da folha de cada área com o faturamento dela (o custo é mensal e o faturamento é do contrato inteiro, então seria preciso colocar os dois na mesma base de tempo)
- Listar os funcionários que não fecharam nenhum contrato e quanto a empresa gasta com eles
- Verificar a concentração de receita nos maiores clientes
- Com 18 a 26 pessoas por área, diferenças pequenas entre áreas não são conclusivas
