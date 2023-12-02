## Start

`npm install` : Baixar dependências 

`npx next` : Subir servidor

## Variáveis de ambiente

Para alguns fins de segurança, utilizamos algumas variáveis de ambiente, que definem alguns valores,
mas que não serão versionados no GIT, isso é muito importante em casos de dados confidencias, como tokens. 

### Variáveis atuais do projeto: 

1. **GOOGLE_CLIENT_ID** <br>
   Descrição: ID gerado pelo google cloud API.
2. **GOOGLE_CLIENT_SECRET** <br>
   Descrição: Chave secreta gerada pelo google cloud API.
3. **NEXTAUTH_URL** <br>
   * Descrição: URL base da aplicação, necessário para que funcione a autenticação.
   * Exemplo: **http://localhost:3000**
4. **NEXTAUTH_SECRET** <br>
   * Descrição: Usado para criptografar o JWT NextAuth.js e para fazer hash de tokens de verificação de e-mail. 
   * Exemplo: BATATINHA@123
5. **NEXT_PUBLIC_API_BASE_URL** <br>
   * Valor: 
     * API Local (servidor backend executando na sua máquina) : http://localhost:8080
     * API no Render (pode levar um tempo para o servidor iniciar) : https://emissorcertificadosbackend.onrender.com/
   * Observação: É necessário que essa variável comece com **NEXT_PUBLIC_** para que o Client consiga visualizar, como é apenas o link da API, não deve causar problemas.
