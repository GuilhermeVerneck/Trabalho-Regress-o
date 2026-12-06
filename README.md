# Gravidez na adolescência nos municípios brasileiros em 2022

Trabalho final de Inferência e Análise de Regressão (UC 4401, Turma Integral), UNIFESP, Instituto de Ciência e Tecnologia, Campus São José dos Campos.

Investigamos quais características dos municípios estão associadas à proporção de nascidos vivos de mães adolescentes (10 a 19 anos) em 2022, usando regressão linear múltipla.

## Dados

- **Resposta:** % de nascidos vivos de mães com 10 a 19 anos, calculada a partir dos microdados do SINASC 2022 (2.561.922 nascidos vivos), agrupados pelo município de residência da mãe.
- **Explicativas:** cobertura da Atenção Primária (e-Gestor APS), médicos por mil habitantes (CNES), renda per capita, alfabetização, % de população rural, população e densidade demográfica (Censo 2022).
- **Base analítica:** 5.103 municípios com pelo menos 30 nascidos vivos.

## Principais resultados

- O modelo final explica 48,8% da variação entre municípios (R² ajustado de 0,487).
- Renda e densidade demográfica têm as associações mais fortes: municípios mais ricos e mais urbanos têm proporções menores de mães adolescentes.
- Os resíduos se agrupam por região, o que sugere uma variável omitida. Incluir a região no modelo é o próximo passo.

## Estrutura

- `Entregas/Relatorio_segunda_entrega.pdf`: relatório final
- `Entregas/SegundaEntregaTrabalhoRLM.ipynb`: notebook em R, com toda a análise
- `Entregas/planilha_segunda_entrega.xlsx`: base usada no notebook, com dicionário de variáveis
- `Entregas/segunda_entrega/preparo_base_sinasc.R`: script que gera a planilha a partir dos microdados
- `Entregas/segunda_entrega/relatorio/`: fonte LaTeX do relatório e figuras
- `Dados/Tabelas/`: tabelas originais (SINASC, CNES, e-Gestor APS, IBGE)

## Como reproduzir

1. Abra o notebook no Google Colab, com kernel R.
2. Envie `planilha_segunda_entrega.xlsx` para a pasta da sessão.
3. Execute as células em ordem. A primeira instala os pacotes que faltarem.

Para refazer a planilha a partir dos dados brutos, extraia `Dados/Tabelas/SINASC_2022.rar` e rode `preparo_base_sinasc.R`.

## Autores

- Guilherme da Rocha Verneck Braz
- Marcos Paulo Crisp Modesto
- Luís Inácio Campos Alves
- Clara Yumi Shiraishi
