# Comando de Correção de Bug

## Visão Geral

Este comando lê uma issue do GitHub por ID e tenta corrigir automaticamente o bug relatado.

## Uso

```bash
/bug-fix <issue-id> [flags]
```

## Exemplos

```bash
# Corrigir issue #123
/bug-fix 123

# Corrigir issue com análise detalhada
/bug-fix 123 --analyze

# Corrigir issue com geração de testes
/bug-fix 123 --with-tests
```

## Processo

1. Buscar detalhes da issue usando `gh issue view <issue-id>`
2. Analisar a descrição da issue e comentários
3. Buscar código relacionado no repositório
4. Identificar a causa raiz
5. Implementar uma correção
6. Validar a correção
7. Criar testes se solicitado
8. Preparar mensagem de commit referenciando a issue

## Flags

- `--analyze` - Realizar análise profunda antes de corrigir
- `--with-tests` - Gerar testes para a correção
- `--branch <name>` - Criar correção em branch específico
- `--dry-run` - Mostrar o que seria alterado sem fazer mudanças

## Detalhes de Implementação

### Passo 1: Buscar Issue

```bash
gh issue view <issue-id> --json title,body,comments,labels
```

### Passo 2: Analisar Issue

- Extrair mensagens de erro, stack traces
- Identificar componentes afetados
- Entender comportamento esperado vs real

### Passo 3: Buscar Codebase

- Usar Grep/Glob para encontrar arquivos relevantes
- Analisar padrões de erro
- Identificar locais potenciais de correção

### Passo 4: Implementar Correção

- Aplicar mudanças mínimas para corrigir a issue
- Garantir compatibilidade reversa
- Seguir padrões de código existentes

### Passo 5: Validação

- Executar testes existentes
- Verificar se a correção resolve a issue
- Verificar regressões

### Passo 6: Criar Branch e Commit

```bash
git checkout -b fix/issue-<issue-id>
git add .
git commit -m "fix: <issue-title>

Fixes #<issue-id>"
```

## Tratamento de Erros

- Issue não encontrada: Sugerir verificar número da issue e repositório
- Incapaz de identificar correção: Fornecer resultados da análise para intervenção manual
- Testes falham após correção: Reverter e reportar descobertas

## Integração

- Funciona com GitHub CLI (`gh`)
- Integra com frameworks de teste existentes
- Segue formato de commit convencional
- Compatível com workflows CI/CD