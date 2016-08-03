### Criação usuário
Recurso utilizado para criação do usuário .  
**Rota**: `/api/user` .  
**Método**: POST .  
**Parâmetro**: [JSON](https://github.com/rdiego26/cs-desafio-node/blob/master/artefacts/docs/create-user.json) .  
**Retorno com sucesso**: status 200 e [dados do usuário](https://github.com/rdiego26/cs-desafio-node/blob/master/artefacts/docs/user.json) .  
**Retorno de email já existente**: status 500 e mensagem `{ mensagem: 'E-mail já existente' }`.  
**Retorno em erro**: status 500 .  


### Sign-in
Recurso utilizado para realizar o sign-in do usuário .  
**Rota**: `/api/user/signin` .  
**Método**: POST .  
**Parâmetro**: [JSON](https://github.com/rdiego26/cs-desafio-node/blob/master/artefacts/docs/signin-user.json) .  
**Retorno com sucesso**: status 200 e [dados do usuário](https://github.com/rdiego26/cs-desafio-node/blob/master/artefacts/docs/user.json) .  
**Retorno de email inexistente**: status 400 e mensagem `{ mensagem: 'Usuário e/ou senha inválidos' }`.  
**Retorno de email existente e senha incorreta**: status 401 e mensagem `{ mensagem: 'Usuário e/ou senha inválidos' }`.  
**Retorno em erro**: status 500 .  