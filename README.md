# 🃏 Super Trunfo - Nível Aventureiro (Estácio - Exercício 02)

Este projeto é o **segundo desafio prático** do jogo **Super Trunfo de Países/Cidades**, desenvolvido em linguagem C.  
O objetivo é evoluir o sistema criado no nível **Novato**, adicionando **cálculos matemáticos** e **novas propriedades derivadas** das informações cadastradas.

---

## 🎯 Objetivo do Exercício

Aprimorar o programa em C para cadastrar **duas cartas** do Super Trunfo e, além de exibir os dados informados pelo usuário, também calcular e apresentar:

- **Densidade Populacional**: População ÷ Área.  
- **PIB per Capita**: PIB ÷ População.  

---

## 📋 Dados de cada carta

Cada carta deve armazenar as seguintes informações:

- **Estado:** Uma letra de `A` a `H` (char).  
- **Código da Carta:** A letra do estado seguida de um número de `01` a `04` (string).  
- **Nome da Cidade:** Nome da cidade (string).  
- **População:** Número de habitantes (int).  
- **Área:** Área da cidade em km² (float).  
- **PIB:** Produto Interno Bruto em bilhões de reais (float).  
- **Número de Pontos Turísticos:** Quantidade de pontos turísticos (int).  
- **Densidade Populacional:** População ÷ Área (float).  
- **PIB per Capita:** PIB ÷ População (float).  

---

## 📌 Regras e Simplificações

- O programa deve **cadastrar apenas duas cartas**.  
- Não utilizar **estruturas de repetição** (`for`, `while`) nem **estruturas de decisão** (`if`, `else`).  
- O código deve ser uma **sequência linear de instruções**.  
- O foco é **ler, calcular e exibir** as informações.  

---

## 🖥️ Exemplo de Execução

### Entrada do Usuário:
```
Cadastro da Carta 1
Digite o estado (A-H): A
Digite o código da carta (Ex: A01): A01
Digite o nome da cidade: São Paulo
Digite a população: 12325000
Digite a área em km²: 1521.11
Digite o PIB (em bilhões de reais): 699.28
Digite o número de pontos turísticos: 50

Cadastro da Carta 2
Digite o estado (A-H): B
Digite o código da carta (Ex: B02): B02
Digite o nome da cidade: Rio de Janeiro
Digite a população: 6748000
Digite a área em km²: 1200.25
Digite o PIB (em bilhões de reais): 300.50
Digite o número de pontos turísticos: 30
```

### Saída esperada:
```
=== Carta 1 ===
Estado: A
Código: A01
Nome da Cidade: São Paulo
População: 12325000
Área: 1521.11 km²
PIB: 699.28 bilhões de reais
Número de Pontos Turísticos: 50
Densidade Populacional: 8102.47 hab/km²
PIB per Capita: 56724.32 reais

=== Carta 2 ===
Estado: B
Código: B02
Nome da Cidade: Rio de Janeiro
População: 6748000
Área: 1200.25 km²
PIB: 300.50 bilhões de reais
Número de Pontos Turísticos: 30
Densidade Populacional: 5622.24 hab/km²
PIB per Capita: 44532.91 reais
```

---

## 🛠️ Tecnologias Utilizadas

- Linguagem **C**
- Entrada/Saída padrão (`scanf` e `printf`)
- Operações matemáticas com **float**

---

## 🚀 Como Executar

1. Compile o programa:
   ```bash
   gcc super_trunfo.c -o super_trunfo
   ```

2. Execute o programa:
   ```bash
   ./super_trunfo
   ```

3. Digite os dados solicitados para cadastrar as duas cartas e veja os cálculos exibidos.  

---

## ✅ Critérios de Avaliação

- O programa **compila sem erros**.  
- As informações das cartas são **lidas corretamente**.  
- A **densidade populacional** e o **PIB per capita** são calculados e exibidos com **duas casas decimais**.  
- O código é **simples, indentado e comentado** para melhor legibilidade.  

---

📚 Exercício da disciplina de **Programação Estruturada (Estácio)**.  
👨‍💻 Nível: **Aventureiro**
