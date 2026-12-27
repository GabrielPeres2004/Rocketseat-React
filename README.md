# Rocketseat React

Este repositório reúne os projetos desenvolvidos na trilha **Ignite React** da Rocketseat, centralizados em um único backup.

## Projetos incluídos

| Projeto | Status | Descrição |
| :--- | :--- | :--- |
| **1 IGNITE FEED** | Finalizado | Feed de posts e comentários em React + TypeScript com Vite, CSS Modules e `date-fns`. Permite adicionar, validar, excluir e aplaudir comentários. |
| **2 TODO LIST** | Finalizado | Lista de tarefas (Desafio 01) em React + TypeScript com Tailwind CSS e persistência em `localStorage`. Permite adicionar, concluir e excluir tarefas com contadores. |
| **react-timer** | Incompleto (arquivado) | Temporizador estilo Pomodoro com React, TypeScript, Vite, `styled-components`, `react-router-dom`, `react-hook-form` e `zod`. Mantido apenas para registro de estudo (sem previsão de continuidade). |

### Estado em que `react-timer` foi arquivado
- `CyclesContext` está restrito à `Home` (não é compartilhado com `History`).
- A página `History` usa dados estáticos de exemplo (e possui o cabeçalho `Duração` duplicado).
- Não há persistência em `localStorage`, e `activeCycleId` não é resetado ao finalizar um ciclo.
- O `README.md` interno ainda é o template padrão do Vite.

## Como executar

Entre na pasta do projeto desejado, instale as dependências e inicie o servidor de desenvolvimento:

```bash
npm install
npm run dev
```

## Observações

- Pastas `node_modules/`, builds (`dist/`), caches, arquivos `.env`, chaves e bancos locais (`*.db`) são ignorados pelo `.gitignore`.
