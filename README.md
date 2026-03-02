# React Boilerplate (CRA + ESLint v9 + Prettier + Husky)

Este é um boilerplate robusto para iniciar projetos React utilizando o **Create React App**, mas atualizado para usar as ferramentas de qualidade de código mais modernas de 2025.

## Tech Stack & Ferramentas

- **Framework:** React (Create React App)
- **Linter:** ESLint v9 (Flat Config)
- **Formatador:** Prettier
- **Git Hooks:** Husky + lint-staged
- **Editor:** VS Code (Configuração automatizada)

---

## Passo a Passo da Configuração

Se você precisar recriar este ambiente do zero, siga as etapas abaixo na ordem exata para evitar conflitos de versão entre o CRA antigo e o ESLint novo.

### 1. Criação do Projeto

Inicialize o projeto padrão do CRA:

```bash
npx create-react-app meu-projeto
cd meu-projeto

instale as dependencias necessárias
Detalhe, a partir da nova atualização do globals, ele não possui mais globals/index.js, resultante em erro, instale o globals separadamente depois das dependencias abaixo. Assim como a última versão do @eslint/js, a partir da proxima versão, ele não é mais compatível com Flatcompat.
npm install --save-dev eslint@8.57.1 prettier eslint-config-prettier eslint-plugin-react eslint-plugin-react-hooks @eslint/eslintrc@3.3.3 husky lint-staged
npm install @eslint/js@9.39.2
npm install -D globals@13.24.0 - Versão ainda compatível com o /index.js
inicie o eslint, após instalado e configure da forma que achar melhor ou siga a configuração abaixo:

npm init @eslint/config@latest
- To check syntax and find problems;
- JavaScript modules (import/export);
- React;
- Yes (ou No, dependendo do seu projeto);
- Browser

Isso irá criar um arquivo eslint.config.mjs

configure o ambiente (por padrão o CRA não suporta o ESlint v9) - Crie um .env na raíz do projeto e cole:
DISABLE_ESLINT_PLUGIN=true

configuração do prettierrc:
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 80,
  "arrowParens": "always"
}

automação do vscode - Para garantir que o ESlint e o prettier rodem automaticamente ao salvar, crie a pasta .vscode e o arquivo settings.json:

.vscode/settings.json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "eslint.useFlatConfig": true,
  "eslint.validate": [
    "javascript",
    "javascriptreact"
  ],
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "files.associations": {
    "*.js": "javascriptreact"
  }
}

Por fim, configure o husky e o lint-staged, que irá impedir commits com o código fora do padrão:

npm husky init

Configure o pre-commit: .husky/pre-commit e substitua o conteúdo por npx lint-staged

Configure o package.json adicionando a configuração do lint-staged no final do arquivo:

"lint-staged": {
  "src/**/*.{js,jsx,mjs,cjs,ts,tsx}": [
    "eslint --fix",
    "prettier --write"
  ]
}
```

## Regras Importantes:

1. Extensões de Arquivo:

- Componentes React DEVEM usar a extensão .jsx (Ex: App.jsx, Header.jsx).

- Lógica pura ou utilitários podem usar .js.

- Isso é necessário para o Webpack do CRA processar o código corretamente.

2. Extensões do VS Code: Certifique-se de ter instalado e habilitado:

- ESLint (Microsoft)

- Prettier - Code formatter (Prettier)
