# Gravidez na adolescência nos municípios brasileiros em 2022

Trabalho final de Inferência e Análise de Regressão (Turma Integral), UNIFESP, Instituto de Ciência e Tecnologia, Campus São José dos Campos.

Investigamos quais características dos municípios estão associadas à proporção de nascidos vivos de mães adolescentes (10 a 19 anos) em 2022, usando regressão linear múltipla.

## Dados

- **Resposta:** % de nascidos vivos de mães com 10 a 19 anos, calculada a partir dos microdados do SINASC 2022 (2.561.922 nascidos vivos), agrupados pelo município de residência da mãe.
- **Explicativas:** cobertura da Atenção Primária (e-Gestor APS), médicos por mil habitantes (CNES), renda per capita, alfabetização, % de população rural, população e densidade demográfica (Censo 2022).
- **Base:** 5.569 dos 5.570 municípios. Lavras do Sul (RS) já faltava na base da primeira entrega, que foi montada a partir da tabela de cobertura vacinal.
- **Base analítica:** 5.103 municípios com pelo menos 30 nascidos vivos.

## Principais resultados

- O modelo final explica 48,8% da variação entre municípios (R² ajustado de 0,487).
- Renda e densidade demográfica têm as associações mais fortes: municípios mais ricos e mais urbanos têm proporções menores de mães adolescentes.
- Os resíduos se agrupam por região, o que sugere uma variável omitida. Incluir a região no modelo é o próximo passo.

## Arquivos

- `SegundaEntregaTrabalhoRLM.ipynb`: notebook em R, com toda a análise e as saídas já executadas.
- `planilha_segunda_entrega.xlsx`: base usada no notebook. A aba `dados` tem uma linha por município, e a aba `dicionario` descreve cada coluna e sua fonte.
- `planilha_dados_originais_e_transformados.xlsx`: base da primeira entrega, com as variáveis municipais antes e depois das transformações, o dicionário e os resultados do Box–Tidwell e das correlações. As explicativas da segunda entrega vêm dela.

Os microdados do SINASC (cerca de 900 MB) não estão no repositório. Eles estão no [portal de dados abertos do Ministério da Saúde](https://dadosabertos.saude.gov.br/dataset/sistema-de-informacao-sobre-nascidos-vivos-sinasc).

## Como reproduzir

1. Abra `SegundaEntregaTrabalhoRLM.ipynb` no Google Colab, com o ambiente de execução em R.
2. Envie `planilha_segunda_entrega.xlsx` para a pasta da sessão.
3. Execute as células em ordem. A primeira instala os pacotes que faltarem: readxl, car, corrgram, GGally, olsrr, nortest, lmtest, sandwich e knitr.

A célula do critério do R² ajustado ajusta os 8.191 subconjuntos de termos e leva alguns minutos.

## Autores

- Guilherme da Rocha Verneck Braz
- Marcos Paulo Crisp Modesto
- Luís Inácio Campos Alves
- Clara Yumi Shiraishi
