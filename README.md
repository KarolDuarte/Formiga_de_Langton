# 🐜 Formiga de Langton | Python

Este projeto implementa uma simulação da **Formiga de Langton**
utilizando Python, NumPy e Matplotlib.

A Formiga de Langton é um autômato celular que segue regras simples
de movimento e alteração das células de uma grade binária.
Apesar dessas regras determinísticas, seu comportamento apresenta
padrões complexos e aparentemente caóticos.

## 🎯 Objetivos

- Simular o movimento da Formiga de Langton.
- Visualizar sua evolução por meio de animações.
- Investigar o surgimento de padrões periódicos.
- Identificar automaticamente o início e o período das repetições.
- Calcular o deslocamento espacial associado ao padrão.

## 🔍 Resultados

A simulação permitiu identificar a formação da chamada
**estrada de Langton**, um padrão periódico que surge após
uma fase de comportamento irregular.

O algoritmo desenvolvido identificou:

- **Início da periodicidade:** índice 9976.
- **Período:** 104 movimentos.
- **Deslocamento por período:** 2 células para oeste e 2 para sul.

A detecção foi realizada por meio da comparação de sequências
de direções, sem definir previamente o período esperado.

## 🛠️ Tecnologias

- Python
- NumPy
- Matplotlib
- Jupyter Notebook
- FFmpeg

## 📚 Aprendizados

O projeto permitiu explorar conceitos de simulação computacional,
manipulação de matrizes, animação de dados e desenvolvimento
de algoritmos para identificação de padrões.

Além da visualização, o objetivo foi compreender como regras
simples podem produzir comportamentos complexos.

## 🚀 Como executar

### 1. Baixe o projeto

Clone o repositório ou faça o download dos arquivos pelo GitHub.

### 2. Instale as dependências

É necessário ter o Python instalado. No terminal, execute:

```
pip install -r requirements.txt
```

O `imageio-ffmpeg` é utilizado para gerar as animações em formato MP4.

### 3. Abra o Jupyter Notebook

No terminal, dentro da pasta do projeto, execute:

```
jupyter lab
```

O JupyterLab será aberto no navegador.

### 4. Execute a simulação

1. Abra o arquivo `.ipynb` do projeto.
2. Selecione o kernel Python.
3. Execute as células na ordem apresentada.
4. Ajuste os parâmetros da simulação, como o tamanho da grade e o número de ciclos.
5. Execute as células de visualização e análise de periodicidade.

### 5. Visualize os resultados

O notebook permite:

- Visualizar o movimento da formiga.
- Gerar animações em MP4.
- Identificar o início da periodicidade.
- Calcular o período e o deslocamento espacial do padrão.

**Observação:** a geração de vídeos utiliza o FFmpeg. Caso o Matplotlib não reconheça o executável, será necessário configurar seu caminho no ambiente Python.