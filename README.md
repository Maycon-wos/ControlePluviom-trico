# 🌧️ Sistema de Controle Pluviométrico

## 1. Descrição

Este projeto é uma aplicação de console desenvolvida em **linguagem C** para a análise e visualização de dados pluviométricos. O objetivo principal é demonstrar o uso de conceitos fundamentais da programação em C, como **gerenciamento dinâmico de memória**, **ponteiros**, **matrizes bidimensionais** e **modularização do código**, em um contexto prático.

O programa oferece uma solução flexível para registrar dados de chuva em diferentes localidades (bairros) ao longo de um período (dias) definido pelo usuário. Após a coleta dos dados, ele realiza uma análise estatística e apresenta os resultados de forma tabular e visualmente intuitiva através de um **mapa de calor (heatmap)** no terminal.

## 2. Funcionalidades

### 2.1. Entrada de Dados Dinâmica
O usuário tem total controle sobre as dimensões da análise, definindo o número de dias e o número de bairros. A memória para a matriz de dados é alocada dinamicamente, garantindo eficiência e adaptabilidade a diferentes volumes de dados.

*Exemplo: Solicitação das dimensões da matriz.*

### 2.2. Registro de Chuvas
Interface simples e direta para a inserção dos dados de precipitação (em milímetros) para cada dia e bairro especificado.

*Exemplo: Inserção dos dados de chuva.*

### 2.3. Relatório Tabular
Apresentação clara e formatada de todos os dados de chuva inseridos, organizados em uma tabela de fácil leitura no console.

*Exemplo: Tabela de dados de chuva.*

### 2.4. Análise Estatística
O programa executa cálculos estatísticos importantes sobre os dados coletados:
* **Total de Chuva por Bairro:** Soma a precipitação acumulada em cada localidade.
* **Dia de Pico:** Identifica o dia com o maior volume total de chuva em todos os bairros.
* **Média Geral de Chuva:** Calcula a precipitação média em todo o período e em todas as localidades.

*Exemplo: Análise estatística dos dados.*

### 2.5. Visualização com Heatmap
Um mapa de calor é gerado diretamente no terminal, utilizando diferentes caracteres para representar a intensidade da chuva. Isso permite uma interpretação visual rápida e eficaz dos padrões pluviométricos.

*Exemplo: Heatmap de intensidade pluviométrica.*

## 3. Conceitos de C Aplicados

Este projeto é um excelente exercício para reforçar conhecimentos em:
* **Gerenciamento de Memória:** Uso de `malloc()` e `free()` para alocação e desalocação dinâmica de memória na Heap, crucial para evitar *memory leaks*.
* **Ponteiros:** Manipulação de ponteiros e ponteiros para ponteiros (`float**`) para construir a matriz dinâmica.
* **Estruturas de Dados:** Implementação e uso de matrizes bidimensionais para organizar grandes volumes de dados.
* **Controle de Fluxo:** Utilização intensiva de `for` aninhados para percorrer e processar a matriz.
* **Modularização:** Organização do código em funções (`main` e `imprimir_heatmap`) para melhorar a legibilidade e manutenção.
* **I/O (Input/Output):** Uso de `printf()` e `scanf()` para interação com o usuário.
* **Localização:** Configuração do `locale` para exibição correta de caracteres acentuados.

## 4. Tecnologias Utilizadas

* **Linguagem:** C (Padrão C99/C11)
* **Bibliotecas Padrão:** `stdio.h`, `stdlib.h`, `locale.h`
* **Ambiente de Desenvolvimento:** Microsoft Visual Studio (testado), compatível com GCC e Clang.

## 5. Como Compilar e Executar

### Pré-requisitos
* Um compilador C (GCC, Clang ou MSVC).

### Instruções

1.  **Baixe o Código:** Clone este repositório ou baixe o arquivo `chuvasPorBairro.c` diretamente.
2.  **Compile:**
    * **Com GCC (Linux/macOS/MinGW):**
        ```bash
        gcc chuvasPorBairro.c -o chuvasPorBairro -Wall
        ```
    * **Com MSVC (Visual Studio):**
        Abra o arquivo `.c` no Visual Studio e compile (Ctrl+F7) e execute (F5). Para evitar avisos do `scanf`, a diretiva `#define _CRT_SECURE_NO_WARNINGS` já está inclusa no código.

3.  **Execute:**
    * **Em Terminal (Linux/macOS/Windows com GCC):**
        ```bash
        ./chuvasPorBairro
        ```
    * **No Visual Studio:**
        Pressione `F5` para executar em modo depuração, ou `Ctrl+F5` para executar sem depuração.

## 6. Configuração de Acentuação no Console (Windows)

Para garantir que caracteres acentuados (como `ç`, `ã`, `ó`) sejam exibidos corretamente no terminal do Windows, o programa utiliza `setlocale(LC_ALL, "Portuguese");`. Em alguns casos, pode ser necessário configurar manualmente o terminal para usar UTF-8, o que pode ser feito digitando `chcp 65001` no prompt de comando antes de executar o programa.

## 7. Estrutura do Projeto

```
.
├── chuvasPorBairro.c
├── README.md
└── img/
    ├── entrada_dados.png          # Imagem da entrada de dados
    ├── registro_chuvas.png        # Imagem do registro de chuvas
    ├── relatorio_tabular.png      # Imagem do relatório em tabela
    ├── analise_estatistica.png    # Imagem da análise estatística
    └── heatmap.png                # Imagem do heatmap
```

## 8. Autor

* **Nome:** Maycon Wesley de Oliveira Souza
* **Instituição:** Cruzeiro do Sul
* **Data:** Setembro de 2025

