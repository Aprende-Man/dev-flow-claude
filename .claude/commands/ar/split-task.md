---
allowed-tools: all
description: "Dividir tarefa em subtarefas"
---

# /ar:split-task

## Propósito

Dividir tarefas de recurso tasks.md em todas as subtarefas.

## Uso

```
/ar:split-task [recurso]
```

## Argumentos

- `recurso` - nome do recurso em .ar/specs/{recurso}/tasks.md


## Execução
Você precisa executar em paralelo para acelerar o processo.
1. leia .ar/specs/[recurso]/tasks.md cuidadosamente
2. Baseado em seu conteúdo .ar/specs/{recurso}/tasks.md.
3. Coloque cada arquivo de tarefa em .ar/specs/{recurso}/tasks/<número começando de 0001>-<nome-tarefa>.md, siga o número de tarefas principais primárias listadas em tasks.md exatamente e não adicione nenhum trabalho extra.