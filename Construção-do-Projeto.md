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

### ENTIDADES
Já temos nosso banco criado então vamos colocar a mão na massa. Seguindo nas etapas vamos começar a criar nossas entidades que ficara no nosso pacote **domain**, aqui é onde vai conter nossos modelos de objetos, sendo eles o **Usuario** e **AplicacaoVacina**. Aqui teremos também validações referentes a cada atributo desses objetos, como a obrigatoriedade de existir informação e validação de CPF.

* **Entidade Usuario**: Contém todos os atributos que será cadastrado na tabela **usuario**. A classe contém a definição da geração de ID, validações, construtor e os get de cada atributo.

* **Entidade AplicacaoVacina**: Contém todos os atributos que será cadastrado na tabela **aplicacao_vacina**. A classe contém a definição da geração de ID, validações, relacionamento com a tabela **usuario**, construtor e os get de cada atributo.

Falando de uma maneira geral, também temos nossas classes DTO, utilizadas para transporte dos nossos dados de cada entidade. Essas classes são compostas por agrupamento de atributos, construtor, get e set.

### REPOSITÓRIOS
Chegamos na construção nos nossos poderosos repositórios que ficara no nosso pacote **repository**, aqui será onde vamos criar as nossas query, sendo construída com base nas nossas entidades. Vale lembrar que estendendo JpaRepository ele já nos dá diversos métodos pré-implementados, facilitando demais nossa vidinha.

* **Repositório UsuarioRepository**: Responsável pelo repositório da tabela **usuario**. Contém dois métodos de consultas, temos um método que retorna uma lista de registros de usuários de acordo com o e-mail informado, e outro método que retorna uma lista de registros de usuários conforme o parâmetro de pesquisa do cpf.

<p align="center">
  <img src="https://github.com/queity/image-projects/blob/master/imagens-vac/repository-usuario.png">
</p>

* **Repositório AplicacaoVacinaRepository**: Responsável pelo repositório da tabela **aplicacao_vacina**.

<p align="center">
  <img src="https://github.com/queity/image-projects/blob/master/imagens-vac/repository-vacina.png">
</p>

### SERVIÇOS
Agora vamos iniciar a construção dos nossos serviços que ficara no nosso pacote **manager**. Aqui é onde vamos criar nossos métodos de cadastro e fazer a ligação com nossos repositórios.

* **Serviço UsuarioManager**: Contém métodos de cadastro de usuários e de validar as informações do usuário, onde no cadastrar ele recebe nosso **DTO** vindo do **controller**, efetua a validação de cada atributo, incluindo também a verificação de cpf e e-mail únicos, passando nas verificações é acionado o save do nosso repositório, o mesmo sendo efetuado com sucesso é retornado uma nova classe **DTO** com as informações salvas na base de dados.

<p align="center">
  <img src="https://github.com/queity/image-projects/blob/master/imagens-vac/manager-usuario.png">
</p>

* **Serviço AplicacaoVacinaManager**: Contém métodos de cadastro de aplicação de vacina e de validar as informações de entrada para efetuar o
cadastro, incluindo também a verificação da existência do usuário a qual é um atributo de entrada obrigatório, sendo a validação das informações
efetuada com sucesso é acionado o save do repositório, e por fim retorna uma nova classe **DTO** com os dados que foram salvos na base de dados.

<p align="center">
  <img src="https://github.com/queity/image-projects/blob/master/imagens-vac/manager-vacina.png">
</p>