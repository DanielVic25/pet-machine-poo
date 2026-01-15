# 🐾 Pet Machine POO

## 📖 Sobre o Projeto
Este projeto simula o sistema de automação de uma máquina de banho para pets em uma agropecuária. O objetivo foi aplicar conceitos fundamentais de **Programação Orientada a Objetos (POO)** e lógica de gerenciamento de recursos, criando um sistema que controla tanto o atendimento ao cliente (Pet) quanto a manutenção do equipamento.

## ⚙️ Funcionalidades e Arquitetura

O projeto foi estruturado em três pilares principais para separar responsabilidades:

### 1. Entidade (`Pet.java`)
Representa o animal a ser atendido na agropecuária.
- **Estado:** Controla se o animal está limpo ou sujo.
- **Encapsulamento:** Protege os dados do animal, permitindo alteração do estado de higiene apenas via métodos específicos.

### 2. Regras de Negócio (`PetMachine.java`)
É o "motor" do sistema, responsável por toda a lógica de restrição e consumo.
- **Gestão de Insumos:** A máquina opera com tanques limitados (30L de água e 10L de shampoo).
- **Consumo Realista:** Cada banho consome automaticamente 10L de água e 2L de shampoo.
- **Segurança:** - Impede banhos se não houver insumos suficientes.
  - Bloqueia a entrada de novos pets se a máquina estiver suja (`clean = false`).
- **Manutenção:** Possui funcionalidades para reabastecimento de níveis e limpeza (`wash`) do equipamento.

### 3. Interface (`Main.java`)
Sistema de menu interativo via terminal (CLI) para o operador.
- Permite monitorar níveis de água e shampoo em tempo real.
- Gerencia o fluxo de entrada e saída dos animais.
- Executa os comandos de banho e manutenção.

## 🛠️ Tecnologias Utilizadas
- **Linguagem:** Java 21
- **Paradigma:** Orientação a Objetos
- **Conceitos:** Encapsulamento, Métodos Construtores, Variáveis de Instância, Controle de Fluxo (`switch/case`).

---
*Desenvolvido como parte dos estudos em Java e POO.*
