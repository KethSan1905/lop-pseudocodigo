# Exercícios para avaliação de LOP — Problema 3: Par ou Ímpar

Projeto desenvolvido em pseudolinguagem **Tupy** e modelado via fluxogramas no **Draw.io** para leitura de dois números inteiros positivos e verificação de sua paridade, informando ao usuário se ambos são pares, ambos ímpares ou se possuem paridades diferentes.

---

## Histórico de Versões

### Versão 1.0.0
* **Implementação inicial:** Criação da estrutura base do algoritmo com declaração das variáveis inteiras `num1` e `num2`, leitura de dados (`ler`) e verificação condicional (`se` / `senao se` / `senao`) utilizando o operador `mod` para classificar os resultados:
  * Ambos pares (`num1 mod 2 = 0` e `num2 mod 2 = 0`): `"Ambos [num1] e [num2] são pares"`
  * Ambos ímpares (`num1 mod 2 != 0` e `num2 mod 2 != 0`): `"Ambos [num1] e [num2] são ímpares"`
  * Paridades distintas (`senao`): `"Ambos [num1] e [num2] são diferentes"`
* **Fluxograma (`v1.0`):** Modelagem inicial do fluxo de leitura e decisões básicas de paridade.

### Versão 1.1.0
* **O que mudou:**
  1. **Validação de números negativos:** Adição de uma estrutura de repetição `enquanto (num1 < 0) ou (num2 < 0)` antes das condicionais, exibindo a mensagem `"Inválido! Digite apenas números inteiros positivos."` e solicitando nova leitura caso algum valor negativo seja inserido.
  2. **Ajuste textual nas saídas:** Padronização do início das frases de resposta para `"Ambos os números: [num1] e [num2]..."`.
  3. **Detalhamento do fluxograma (`v1.1`):** Inclusão explícita da etapa de inserção de dados pelo usuário, especificação de ambas as variáveis nos losangos de decisão e adição dos rótulos `"SIM"` nas ramificações.
* **O que permaneceu igual:** A declaração das variáveis inteiras `num1` e `num2`, a lógica matemática de verificação de paridade com o operador `mod` e a estrutura condicional encadeada (`se` / `senao se` / `senao`).

### Versão 1.2.0 (Atual)
* **O que mudou:**
  1. **Bloqueio do valor zero (`0`) na validação:**
     * *Antes (`1.1.0`):* A condição `(num1 < 0) ou (num2 < 0)` permitia que o número `0` fosse aceito como inteiro positivo e classificado como par.
     * *Agora (`1.2.0`):* Com `(num1 <= 0) ou (num2 <= 0)`, o zero também é rejeitado, garantindo que apenas números inteiros estritamente positivos sejam processados.
  2. **Correção semântica na mensagem de paridades diferentes:**
     * *Antes (`1.1.0`):* O bloco `senao` exibia `"Ambos os números: [num1] e [num2] são diferentes"`, gerando ambiguidade sobre o critério avaliado.
     * *Agora (`1.2.0`):* A mensagem foi corrigida para `"Os números: [num1] e [num2] têm paridades diferentes"`, deixando explícita a comparação de paridade.
  3. **Refinamento do fluxograma (`v1.2`):** Adição do bloco de exibição dos valores lidos (`Mostrar para o usuário Num1 e Num2`) antes de cada mensagem final de classificação.
* **O que permaneceu igual:** A declaração única das variáveis antes da entrada de dados, a estrutura do laço de validação `enquanto` e as expressões lógicas com `mod 2` para identificação de números pares e ímpares.

---

## Equipe Responsável
* **Gabriel Avelar** e **Kethellin Santana**
