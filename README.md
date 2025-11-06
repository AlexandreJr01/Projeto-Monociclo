# 🧠 Projeto Monociclo MIPS

Simulador de um processador **MIPS Monociclo** implementado em **C**, desenvolvido por uma equipe de três integrantes ao longo de **quatro sprints**.

---

## 😎 Descrição

Este simulador interpreta e executa **instruções binárias no formato MIPS**, utilizando a **arquitetura monociclo**, em que cada instrução é executada em um único ciclo de clock.

Durante a execução, o simulador é capaz de:

- Carregar um arquivo `.mem` contendo as **instruções binárias**.  
- Salvar:
  - Um arquivo `.asm` com as instruções **decodificadas**.  
  - Um arquivo `.dat` com o **conteúdo da memória de dados**.  
- Realizar **retrocesso (back)** de estados, por meio de uma **pilha de estados**, permitindo retornar a múltiplas etapas anteriores da simulação.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** C  
- **Arquitetura:** MIPS Monociclo  
- **Estruturas de Dados:** Pilha (Stack)  
- **Bibliotecas:** `stdio.h`, `stdlib.h`, `string.h`, `math.h`

---

## 🚀 Como Executar

1. Compile o código com o compilador de sua preferência:
   ```bash
   gcc main.c Monociclo.c -o Monociclo
2. Execute
   ```bash
   ./Monociclo
