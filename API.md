### Criação usuário
Recurso utilizado para criação do usuário .  
**Rota**: `/api/login` .  
**Método**: POST .  
**Parâmetro**: [JSON](https://github.com/rdiego26/cs-desafio-node/blob/master/artefacts/docs/create-user.json) .  
**Retorno com sucesso**: status 200 e [dados do usuário](https://github.com/rdiego26/cs-desafio-node/blob/master/artefacts/docs/user.json) .  
**Retorno de email já existente**: status 500 e mensagem `{ mensagem: 'E-mail já existente' }`.  
**Retorno em erro**: status 500 .  