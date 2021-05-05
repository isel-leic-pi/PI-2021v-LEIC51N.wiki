<div style="text-align: center">
Instituto Superior de Engenharia de Lisboa

<div style="font-size: 80%">Licenciatura em Engenharia Informática e de Computadores<br>Licenciatura em Engenharia Informática Redes e Telecomunicações</div>

Programação na Internet

Semestre de Verão de 2020/2021 – **1ª Parte do Trabalho Prático**
</div>

---

# Introdução

A avaliação da componente prática da disciplina de Programação na Internet será realizada com base na aplicação TRINKAS (TRending INformation on Kitchen Awesome Specialities), a ser desenvolvida ao longo do semestre. A aplicação fornece acesso, através de uma interface web (hipermédia), a algumas das funcionalidades disponibilizadas pelo sítio [SPOONACULAR](https://spoonacular.com/), fazendo para esse efeito uso da sua Web API:
[https://spoonacular.com/food-api/docs](https://spoonacular.com/food-api/docs). Para ter acesso a esta API, cada grupo tem de [criar uma conta](https://spoonacular.com/food-api/console#Dashboard) de modo a obter uma API-KEY para autenticar cada pedido da forma indicada [aqui](https://spoonacular.com/food-api/docs#Authentication)

O desenvolvimento da aplicação TRINKAS é faseado em três enunciados (Parte 1, Parte 2 e Parte 3). Em cada enunciado é definida a data limite de entrega da solução, um detalhe não negociável. A entrega é realizada através da criação da tag **ParteX** no repositório GitHub do grupo, onde X corresponde ao número da parte a entregar.

Para cada funcionalidade da aplicação TRINKAS deve ser definida a rota HTTP correspondente que a implementa. A descrição de todos os recursos e respetivas ações devem constar no wiki do repositório no formato [OpenAPI Specification 2.0](https://swagger.io/docs/specification/about/). No repositório deve ainda constar um ficheiro com o script de testes de integração que valide o correto atendimento das rotas da aplicação. Deve ainda incluir as **instruções de execução do script de testes de integração**.

Na documentação de cada funcionalidade deve no mínimo constar: o tipo de pedido HTTP, o respetivo Uri, o formato e conteúdo do pedido (caso exista) e o formato e conteúdo da resposta.
Resumo dos artefactos a submeter na entrega:

* Directoria node.js com a o código da aplicação
* Wiki com a documentação da API
* Conjunto de testes à API

**Data limite de entrega da 1ª parte: 31/05/2021-23h59**.

# Requisitos Funcionais

Desenvolver uma aplicação Web que disponibiliza uma Web API que segue os princípios REST, com respostas em formato Json e que suporta as seguintes funcionalidades:

* Obter a lista das receitas mais populares
* Pesquisar receitas por palavras que constam no seu nome
* Gerir grupos de receitas favoritas
  * Criar grupo atribuindo-lhe um nome e descrição
  * Editar grupo, alterando o seu nome e descrição
  * Apagar grupo
  * Listar todos os grupos
  * Obter os detalhes de um grupo, com o seu nome, descrição e nomes dos receitas que o constituem.
  * Adicionar uma receita a um grupo (a mesma receita não pode pertencer mais que uma vez a um grupo)
  * Remover uma receita de um grupo
  * Obter as receitas de um grupo entre dois valores mínimo e máximo calorias. Estes valores entre 0 e 800, são ambos opcionais e parametrizáveis no pedido. Os resultados vêm ordenadas por ordem crescente das calorias.

# Requisitos Não Funcionais

A aplicação devem ser desenvolvida com a tecnologia Node.js. Para o atendimento de pedidos HTTP deve ser usado o módulo [express](https://expressjs.com/). Para realização de pedidos, pode ser usado o módulo http ou em alternativa o módulo [urllib](https://www.npmjs.com/package/urllib).

A API SPOONACULAR é usada para obtenção de dados (consulta) sobre os jogos. Desta API, devem ser usados os seguintes *recursos*:

* [Search Receipes](https://api-docs.spoonacular.com/#game)
* [Get Recipe Information](https://spoonacular.com/food-api/docs#Get-Recipe-Information)

Para entender o modo de funcionamento da API devem, pelo menos, ler as seguintes secções da documentação:

* [Authentication](https://spoonacular.com/food-api/docs#Authentication)
* [Quotas](https://spoonacular.com/food-api/docs#Quotas)

Os dados que são próprios da aplicação, que podem ser criados alterados e apagados, nomeadamente toda a gestão de grupos, devem ser guardados em memória apenas, ou seja, quando aplicação termina os dados perdem-se.

Qualquer um dos módulos base do Node.js pode ser usado. Além destes, nesta 1ª parte do trabalho, **APENAS**podem ser usados os seguintes módulos:

* express - Atendimento de pedidos HTTP
* body-parser
* urllib – Realização de pedidos HTTP
* debug – Mensagens de debug
* mocha ou jest – Testes unitários
* frisby - Testes de integração.
  
**Qualquer outro módulo que pretenda usar, deve ser previamente debatido e autorizado pelo respetivo docente**.

Todos os pedidos PUT e POST devem enviar os seus dados no corpo do pedido (_body_) e não na _query string_.
A aplicação servidora deve ser constituída por <u>pelo menos</u> 5 módulos Node:

* <code>trinkas-server.js</code> - ficheiro que constitui o ponto de entrada na aplicação servidora
* <code>trinkas-web-api.js</code> -  implementação dos rotas HTTP que constituem a API REST da aplicação Web
* <code>trinkas-services.js</code> - implementação da lógica de cada uma das funcionalidades da aplicação
* <code>spoonacular-data.js</code> - acesso à API SPOONACULAR.
* <code>trinkas-db.js</code> - acesso ao repositório em memória.

As dependência entre estes módulos é a seguinte:

<pre>
trinkas-server.js -> trinkas-web-api.js -> trinkas-services.js -> spoonacular-data.js
                                                            -> trinkas-db.js
</pre>

A metodologia de desenvolvimento da aplicação servidora deve ser a seguinte e por esta ordem:

1. Desenhar e documentar as rotas da API (tipo de pedido HTTP + URL+exemplo de conteúdo da resposta) no wiki do repositório do grupo
2. Criar testes de integração que testam as rotas da API
3. Implementar o módulo de entrada da aplicação servidora: <code>trinkas-server.js</code>. Para este módulo não é necessário criar testes unitários, uma vez que este não deve implementar qualquer lógica que não seja receber alguns argumentos da linha de comando (configuração), iniciar todos os módulos e fornecer as respetivas dependências e iniciar o servidor web. Este módulo pode ir sendo construído à medida que vão sendo implementadas cada uma das rotas em trinkas-web-api.js.
4. No módulo <code>trinkas-web-api.js</code> implementar as rotas da API, uma a uma.
   * Para cada rota implementada, utilizar os testes de integração para verificar o correto funcionamento dessa rota.
   * Apenas passar à implementação da próxima rota quando a anterior estiver completamente implementada e testada.
   * Para cada rota criar um teste de integração que a valida.
   * Nesta fase da implementação do módulo <code>trinkas-web-api.js</code> **usar dados locais (*mock* do <code>trinkas-service.js</code>)**, ou seja, os testes deve ser realizados sem acesso à API do IGDB nem ao repositório.
  
5. Implementar os serviços da aplicação no módulo trinkas-services.js.
   * Seguir uma abordagem semelhante à utilizada em trinkas-web-api.js no desenvolvimento das funcionalidades deste módulo e respetivos testes unitários.
   * À semelhança do módulo trinkas-services.js os testes unitários devem ser executados sem acesso à API do IGDB nem ao repositório de dados em memória (**mocks de spoonacular-data.js e trinkas-db.js**).
6. Implementar os módulos de acesso a dados:
   * <code>spoonacular-data.js</code> - acesso à API TMDb.
   * <code>trinkas-db.js</code> - acesso ao repositório em memória.
