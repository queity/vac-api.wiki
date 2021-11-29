<h1 align="center">Documentação sobre a construção do projeto e suas tecnologias</h1>
<h4 align="center"><i>Pegue um pote de pipoca, aconchegue-se no sofá e curta essa aventura de desenvolvimento em Java comigo.</i></h4>

## CONTEXTO
Vamos iniciar comentando um pouquinho sobre o conteúdo geral da nossa querida **API**. O foco será na construção de um sistema de controle de aplicações de vacinas, onde terá um cadastro para usuários e um cadastro da aplicação de vacinas, sendo assim conterá dois endpoints para efetuar a inserção desses registros.

## TECNOLOGIAS UTILIZADAS
Para a criação da **API**, iremos utilizar a linguagem de programação **Java** e **Spring + Hibernate** como stacks de tecnologia fundamentais na aplicação, sendo essas parceiras legais no desenvolvimento, que nos auxilia a ter um controle e manipulação do sistema de forma pratica e rápida. A utilização das tecnologias citadas foi definida por trazerem facilidade e praticidade no desenvolvimento de aplicações.

### TECNOLOGIAS DO MUNDO SPRING
* **Spring Web:** É utilizado para a construção de serviços da web, incluindo RESTful.
* **Spring Boot DevTools:** Ferramenta que fornece recursos adicionais de tempo de desenvolvimento melhorando a performance da aplicação.
* **MySQL Driver:** Driver de conexão ao banco de dados MySQL.
* **Validation:** O nosso querido Bean Validation, auxiliando com suas diversas validações já embutidas e claro possui implementação para adicionar restrições customizadas, esse carinha aqui permite validar objetos com facilidade.
* **Spring Data JPA:** Utilizado na criação dos nossos repositórios, possui diversas funcionalidades já pré-implementadas trazendo facilidade e praticidade para nosso desenvolvimento.
* **SpringFox:** Ferramenta que fornece recursos para a criação da documentação de especificação Swagger, possui uma interface bem amigável para expor as documentações da nossa API REST.

## CONSTRUÇÃO DA API
Seguindo para a etapa da construção da nossa aplicação, vamos primeiramente criar toda a modelagem da nossa base de dados, com as tabelas e seus relacionamentos. Levando em consideração que o objetivo do sistema é cadastro de Usuários e cadastro de Aplicação de Vacinas, vamos ter duas tabelas, segue esse modelo bem bonito do nosso banco:

<p align="center">
  <img src="https://github.com/queity/image-projects/blob/master/imagens-vac/modelo-base-dados.png">
</p>