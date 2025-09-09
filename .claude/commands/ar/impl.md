---
allowed-tools: all
description: "Implementar especificações épicas com revisão e teste automatizados"
---

# /ar:impl - Implementar especificações de tarefas com revisão e teste automatizados

## Propósito

Implementar especificações de tarefas com revisão e teste automatizados.

## Uso

```
/ar:impl [recurso] [número-tarefa]
```

## Argumentos

- `recurso` - nome do recurso (ex: implement-maps).
- `número-tarefa` - número da tarefa (ex: 0001, 0002, etc.).

## Execução

Baseado no arquivo de tarefa, descubra quais agentes são necessários para implementar a tarefa. Se backend Python / FastAPI, use @agent-python-backend-expert. Se frontend web, use @frontend-expert. Se o projeto for em nextjs use o agente @nextjs-expert.

O revisor de código deve usar @agent-code-reviewer.

1. encontre o arquivo de tarefa correto em .ar/specs/{recurso}/tasks/. Leia-o cuidadosamente.
2. Pense bem para formar um plano para a implementação.
3. Crie um novo branch git para a implementação. Implemente baseado no plano usando os agentes de codificação corretos. Escreva testes unitários/integração suficientes de acordo.
4. Revise o código com @agent-code-reviewer. Se o código não estiver funcionando como esperado, corrija o código e repita o processo.
5. Uma vez que o código esteja funcionando como esperado (ex: para Python: ative ambiente UV `cd backend && source .venv/bin/activate`, execute `pytest tests/`, `uv sync` passa sem avisos/problemas), faça commit do código no repositório.
6. (opcional) Se o código tiver um repositório github, faça push do código para o github. Crie um PR para o código usando comando `gh`.
7. Atualize o arquivo de tarefa para refletir as mudanças.