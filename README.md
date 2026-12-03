# Análise da Relação entre Linhas de Código, Complexidade Ciclomática e Defeitos de Software

Projeto final da disciplina de Métodos de Computação Experimental e Quantitativa (MCEQ) do curso de Engenharia de Software da PUC-Campinas.

## Integrantes

- Arthur Azevedo Locce Baptista – 24012300  
- Ryan Chaves Dias – 24000738 
- Sophia Franco de Godoy – 24000833

## Objetivo

Investigar se a diferença média de linhas de código (LOC) entre módulos com e sem defeitos varia conforme o nível de complexidade ciclomática.

## Base de dados

- Nome: NASA/PROMISE KC1
- Plataforma: OpenML
- Versão: 1
- Identificador: 1067
- Fonte: https://www.openml.org/d/1067
- Tipo de estudo: observacional
- Autor original: Mike Chapman (NASA)
- Ano associado à fonte original: 2004
- Origem: NASA Metrics Data Program / tera-PROMISE
- Licença informada pelo OpenML: Public
- Data de acesso: 15/11/2026
  
## Tecnologias utilizadas

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- SciPy

## Como executar o projeto

1. Baixe o arquivo `analise_kc1.ipynb` deste repositório.
2. Acesse https://colab.research.google.com/.
3. Faça o upload do notebook.
4. No menu Ambiente de execução, selecione Executar tudo.
5. Aguarde o download automático da base de dados.
6. Caso o download automático falhe, baixe a base no OpenML e faça o upload conforme as instruções do notebook.
7. Consulte as tabelas, figuras e resultados estatísticos gerados.

## Reprodutibilidade

O notebook realiza a obtenção da base de dados, a remoção de duplicatas, a validação dos registros, a formação dos grupos, a análise descritiva e os testes estatísticos.

Os resultados são armazenados automaticamente na pasta `resultados_kc1_multigrupos`, incluindo tabelas, figuras e um manifesto de execução com informações sobre a base e as versões das principais bibliotecas utilizadas.
