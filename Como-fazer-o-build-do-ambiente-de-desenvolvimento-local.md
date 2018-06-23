# Como configurar o ambiente de desenvolvimento local

## Clonar o repositório
Acesse [a página do github](https://github.com/unb-cic-esw/Observatorio-google) e clone o repositório para um repositório local.

## Criar um banco de dados local e conectá-lo à aplicação
Primeiro é preciso configurar um banco de dados local usando postgreSQL. Para criar e administrar o banco com facilidade recomendamos o uso do [pgAdmin](https://www.pgadmin.org/), mas isso pode ser feito de várias maneiras. Um tutorial do uso do postgres no ubuntu pode ser visto [aqui](https://www.digitalocean.com/community/tutorials/como-instalar-e-utilizar-o-postgresql-no-ubuntu-16-04-pt).

### Criando o banco
As configurações de banco de dado se encontram em "/server/config/config.json". Olhando a entrada para "developlent" pode-se ver e alterar as configurações de banco de dados local. O nome esperado do banco e a porta de conexão podem ser vistas nas entradas "database" e "port", respectivamente. Crie um banco de dados com esse nome e porta.
### Configuração inicial
Podemos usar o [sequelize-cli](https://github.com/sequelize/cli) para fazer as configurações iniciais do banco de dados. Para isso, rode os sequintes comandos:
```
sequelize db:create
sequelize db:migrate
```

Esses comandos vão configurar o banco e rodar todas as migrações em /server/migrations. É possível resetar o banco a qualquer momento com `sequelize db:drop`, que exclui o conteúdo do banco, seguido dos comandos acima.

## Conectando-se ao servidor local
Para subir o servidor local, abra um novo terminal e rode `npm run-script start:dev`. Isso iniciará um servidor local com o [nodemon](https://nodemon.io/), o que permite que a cada mudança no código o servidor se atualize automaticamente. Para testar a conexão abra um browser e conecte-se a localhost:8000. Recomendamos o uso do [postman](https://www.getpostman.com/) para testes de API locais.