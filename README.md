# Rocketseat React

Este repositório reúne os projetos desenvolvidos na trilha **Ignite React** da Rocketseat, centralizados em um único backup.

## Projetos incluídos

| Projeto | Status | Descrição |
| :--- | :--- | :--- |
| **1 IGNITE FEED** | Finalizado | Feed de posts e comentários em React + TypeScript com Vite, CSS Modules e `date-fns`. Permite adicionar, validar, excluir e aplaudir comentários. |
| **2 TODO LIST** | Finalizado | Lista de tarefas (Desafio 01) em React + TypeScript com Tailwind CSS e persistência em `localStorage`. Permite adicionar, concluir e excluir tarefas com contadores. |
| **react-timer** | Em andamento | Temporizador estilo Pomodoro com React, TypeScript, Vite, `styled-components`, `react-router-dom`, `react-hook-form` e `zod`. |

### Pendências em `react-timer`
- Mover `CyclesContext` para um Provider global na aplicação para compartilhar os ciclos entre `Home` e `History`.
- Substituir os dados estáticos da página `History` pelos ciclos reais (e corrigir o cabeçalho `Duração` duplicado).
- Adicionar persistência em `localStorage` e resetar `activeCycleId` ao finalizar um ciclo.
- Atualizar o `README.md` interno (atualmente com o template padrão do Vite).

## Como executar

Entre na pasta do projeto desejado, instale as dependências e inicie o servidor de desenvolvimento:

```bash
npm install
npm run dev
```

## Observações

- Pastas `node_modules/`, builds (`dist/`), caches, arquivos `.env`, chaves e bancos locais (`*.db`) são ignorados pelo `.gitignore`.
