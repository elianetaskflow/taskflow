#Algoritmo 1 - Adicionar Tarefa
INICIO
ESCREVER " Qual é a tua tarefa?"
LER nome_tarefa
SE nome_tarefa = "" ENTÃO
ESCREVER " Qual é a tua tarefa primeiro?!"
SENÃO
GUARDAR nome_tarefa na lista 
ESCREVER "Tarefa adicionada!" 
FIM SE
FIM   

#Algoritmo 2 - Ver Tarefas 
INICIO
SE Lista está vazia ENTÃO
  ESCREVER " Não tens tarefas!"
SENÃO
  PARA CADA tarefa Na lista FAZER 
      ESCREVER tarefa
        FIM PARA
        FIM SE
        FIM

  #Algoritmo 3 - Concluir tarefa
 INICIO
 ESCREVER " Qual tarefa queres concluir?"
Ler tarefa_a_concluir
SE tarefa_a_concluir ESTÁ NA lista ENTÃO
ALTERAR estado DE tarefa_a_concluir PARA "concluída"
 ESCREVER "tarefa concluída!"
 SENÃO
 ESCREVER " Tarefa não encontrada!"
 FIM SE
 FIM
