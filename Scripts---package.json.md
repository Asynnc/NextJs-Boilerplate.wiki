
# scripts

*     "dev": "next dev",
> Inicia em modo desenvolvimento
*     "build": "next build",
> Faz o Build da Aplicação
*     "start": "next start", 
> Inicia em modo de produção (pós processo de build)
*     "lint": "eslint src --max-warnings=0", 
> Executa o Linting sem deixar passar erros
*     "husky": "husky install", 
> Executa as configurações do Husky
*     "test": "jest", 
> Executa os testes criados dentro da estutura dos componentes
*     "test:watch": "yarn test --watch", 
> Executa os testes e observa as mudanças via snapshot
*     "storybook": "start-storybook -s ./public -p 3010", 
> Inicializa o servidor Storybook para visualizar isoladamente os componentes
*     "build-storybook": "build-storybook -s ./public", 
> Faz o Build do Storybook servindo de forma estática os arquivos de imagem
*     "generate": "yarn plop --plopfile ./generators/plopfile.js" 
> Gera automaticamente a estrutura completa de novos componentes a serem criados no projeto, baseado em um template handlebars

