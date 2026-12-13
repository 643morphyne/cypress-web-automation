# Cypress Web Automation

Projeto de automação de testes End-to-End (E2E) com Cypress para validar o fluxo de login da aplicação automationpratice.com.br. O objetivo é garantir que o acesso funcione com credenciais válidas e que erros de preenchimento sejam tratados corretamente.

## Cenários cobertos
- Login com sucesso
- Login com senha inválida *(em implementação)*
- Login com e-mail inválido *(em implementação)*

## Tecnologias
- Node.js
- JavaScript
- Cypress 15.15.0

## Como executar

Pré-requisito: ter o **Node.js** instalado.

```bash
git clone https://github.com/643morphyne/cypress-web-automation.git
cd cypress-web-automation
npm install
npm test
```

Para abrir a interface visual do Cypress:
```bash
npm run cy:open
```

## Autora
- **Morphyne** — [LinkedIn](https://www.linkedin.com/in/aclauabreu)