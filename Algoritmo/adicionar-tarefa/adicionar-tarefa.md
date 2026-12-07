## Algoritmo 1 - Adicionar Tarefa

INICIO
  ESCREVER "Qual é a tua tarefa?"
  LER nome_tarefa
  SE nome_tarefa = "" ENTÃO
    ESCREVER "Qual é a tua tarefa primeiro?!"
  SENÃO
    GUARDAR nome_tarefa na lista
    ESCREVER "Tarefa adicionada!"
  FIM SE
FIM
