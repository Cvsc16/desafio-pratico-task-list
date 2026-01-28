# Desafio Prático — Task List (Kotlin Console)

Projeto simples em **Kotlin puro** (sem Android) para gerenciar uma lista de tarefas via **menu no terminal**.

## ✅ Funcionalidades

- Adicionar uma nova tarefa
- Gerar IDs automáticos usando `companion object`
- Listar tarefas (com destruturação `title` e `isCompleted`)
- Buscar tarefa por ID
- Atualizar status da tarefa (concluir)
- Excluir tarefa por ID
- Filtrar tarefas **concluídas** e **pendentes** usando `filter`
- Validações com `require`/validação manual
- Retorno das operações usando **sealed class** `OperationResult`
- Formatação de tarefa com `Task.toFormattedString()`
- Contagem total de tarefas com `TaskManager.count()`

## 🧱 Estrutura do Projeto

- **Task** (data class)
  - `id: Int`
  - `title: String`
  - `description: String?`
  - `isCompleted: Boolean`
  - `createdAt: LocalDateTime`
  - `companion object` com `create(title, description)` para gerar IDs automaticamente
  - `toFormattedString()` para exibir a tarefa formatada

- **TaskManager**
  - Armazena as tarefas em uma lista mutável (`MutableList<Task>`)
  - Implementa os métodos de manipulação e consulta
  - Retorna `OperationResult` em operações importantes (add, delete, complete, search)

- **OperationResult (sealed class)**
  - `Success(message: String)`
  - `Error(message: String)`

## 🖥️ Exemplo de Saída (esperada)

```txt
Success(message=Tarefa adicionada com sucesso! ID: 1)
Success(message=Tarefa adicionada com sucesso! ID: 2)

Tarefas:
(Comprar pão, false)
(Estudar Kotlin, false)

Success(message=Status da tarefa ID 1 atualizado para true)

Tarefas concluídas:
ID: 1 | Título: Comprar pão | Concluído: true | Criado em: 2024-11-21T21:03:41.735528

Success(message=Tarefa com ID 2 removida com sucesso)
```

## ▶️ Como executar

### Opção 1: IntelliJ IDEA
1. Abra o projeto no IntelliJ
2. Abra o arquivo `.kt` principal (onde está o `main()`)
3. Clique em **Run**

### Opção 2: Kotlin via linha de comando (se tiver configurado)
1. Compile:
   ```bash
   kotlinc Main.kt -include-runtime -d tasklist.jar
   ```
2. Execute:
   ```bash
   java -jar tasklist.jar
   ```

> Substitua `Main.kt` pelo nome real do seu arquivo.

## 📌 Observações importantes

- IDs são gerados automaticamente por `Task.create()`.
- `description` é opcional (se o usuário deixar em branco, vira `null`).
- O projeto é focado em prática de:
  - coleções
  - funções
  - `require` e validações
  - `sealed class`
  - `companion object`
  - `copy()` em data class
  - `filter`, `map`, `find`

## 🧠 Próximos passos (ideias de evolução)

- Criar um método `listarFormatado()` no `TaskManager` para padronizar prints
- Tratar entrada inválida do menu com `else` no `when`
- Padronizar a exibição de `OperationResult` com uma função auxiliar
- Permitir “desfazer conclusão” (toggle do status)
- Persistência simples em arquivo `.txt` ou `.json` (opcional)

## 🎯 Checklist do desafio

- [x] Adicionar tarefa
- [x] Gerar IDs com companion object
- [x] Listar tarefas
- [x] Buscar por ID
- [x] Excluir por ID
- [x] Completar tarefa (status)
- [x] Filtrar concluídas e pendentes
- [x] Validações
- [x] Sealed class para retorno
- [x] Converter tarefa em string formatada
- [x] Contagem de tarefas
