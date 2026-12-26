# angular-crud-example

Exemplo de CRUD de usuários.

**Stack:** Angular 14, Bootstrap 5 e SweetAlert2.

## Estrutura

- `src/app/components`: tabela, botões e navegação.
- `src/app/services/people.service.ts`: chamadas à API.
- `proxy.conf.json`: encaminha as chamadas para http://localhost:3000.
- `test`: testes e configuração do Jest.

## Comandos

```bash
npm install
npm start  # http://localhost:4200
npm run build
npm test
```

## Cuidados

- O app espera uma API em `http://localhost:3000`, que não está neste repositório.
