# Fluxograma - Adicionar Tarefa

```mermaid
flowchart TD
    A([Início]) --> B[Introduzir nome da tarefa]
    B --> C{Tarefa válida?}
    C -- Não --> D[Mostrar o erro]
    C -- Sim --> E[Adicionar a lista]
    E --> F([Fim])
```
