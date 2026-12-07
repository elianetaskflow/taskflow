## Algoritmo 3 - Concluir Tarefa

INICIO
  ESCREVER "Qual tarefa queres concluir?"
  LER tarefa_a_concluir
  SE tarefa_a_concluir ESTÁ NA lista ENTÃO
    ALTERAR estado DE tarefa_a_concluir PARA "concluída"
    ESCREVER "Tarefa concluída!"
  SENÃO
    ESCREVER "Tarefa não encontrada!"
  FIM SE
FIM
