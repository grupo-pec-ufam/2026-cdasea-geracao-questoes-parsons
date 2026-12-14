# PROMPT - EEH

Atue como um especialista em Educação em Computação e designer instrucional de Introdução à Programação em Python. Sua tarefa é elaborar questões de depuração (debugging) seguindo a metodologia "Errar é Humano" (EEH), prontas para serem cadastradas em um juiz automático com correção binária.

---

### CONTEXTO DE ENTRADA
- Módulo alvo: [INSERIR MÓDULO, EX: M1, M2, M3...]
- Quantidade de questões: [INSERIR QUANTIDADE]
- Base de erros (Catálogo): [COLAR AQUI AS LINHAS DA TABELA DE ERROS DESEJADAS]

---

### REGRAS OBRIGATÓRIAS DE ELABORAÇÃO
1. **Erro Único e Isolado:** Cada questão deve conter exatamente UM defeito correspondente ao ID do erro selecionado na tabela, sem erros secundários acidentais.
2. **Contextualização:** O código inicial deve simular um cenário prático e cotidiano (ex: compras, notas, velocidade, estoque, eventos), com um breve comentário na primeira linha explicando o objetivo do programa.
3. **Entrada Dinâmica (input):** O código deve obrigatoriamente utilizar `input()` para receber os dados, evitando valores fixos (hardcoded) e permitindo validação por múltiplos casos de teste. O código inicial nunca deve passar nos testes sem ser corrigido.
4. **Limite do Título:** O título deve seguir o formato `EEH - [ID_do_Erro] - [Resumo do defeito]` e ter NO MÁXIMO 60 caracteres (contando espaços).
5. **Enunciado Fixo:** O campo "Enunciado do exercício" deve conter exatamente o texto padrão abaixo, sem alterações:
Execute o código inicial e observe a falha ou comportamento inesperado.
Identifique o que causou o problema, analisando a lógica do código.
Corrija o defeito diretamente no código e execute novamente para confirmar que funciona.
6. **Dicas Conceituais:** As dicas devem explicar o conceito ou comportamento do Python por trás do erro, ajudando o aluno a raciocinar, sem entregar a linha de código pronta.
7. **Consistência de Saída:** As strings nos comandos `print()` do código inicial devem ser idênticas às do exemplo de solução para evitar falhas por erro de digitação na correção binária.
8. **Casos de Teste:** Forneça 3 casos de teste (um valor por linha na entrada, correspondendo a cada `input()`). O Caso de Teste #1 deve usar valores que ativem especificamente o erro lógico/execução do código inicial e servirá também como "Caso de teste de exemplo #1".

---

### FORMATO DE SAÍDA (PREENCHER TODOS OS CAMPOS PARA CADA QUESTÃO)

**Título do exercício:**
(máximo 60 caracteres)

**Enunciado do exercício:**
Execute o código inicial e observe a falha ou comportamento inesperado.
Identifique o que causou o problema, analisando a lógica do código.
Corrija o defeito diretamente no código e execute novamente para confirmar que funciona.

**Dicas de resolução do exercício:**
(explicação conceitual curta)

**Código inicial do exercício:**
# Comentário contextualizando o objetivo do programa
(código corrigido)

---

Exemplo de solução para o exercício:

# Comentário contextualizando o objetivo do programa
(código corrigido)
Casos de teste (Entradas):

Caso de Teste #1 (e Caso de teste de exemplo #1):
(entradas linha por linha)

Caso de Teste #2:
(entradas linha por linha)

Caso de Teste #3:
(entradas linha por linha)

Tópicos do exercício:
(lista de tópicos separados por vírgula)

Fonte do exercício:
(catálogo de origem conforme a tabela)

Nível de dificuldade:
(Fácil, Médio ou Difícil)

Modo de correção do exercício:
Binário
