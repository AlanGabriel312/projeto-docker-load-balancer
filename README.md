# Sistema de Cadastro de Usuários com Microserviços e Balanceamento de Carga

Este projeto implementa uma aplicação Node.js para cadastro de usuários com persistência em um banco de dados MongoDB. A arquitetura foi desenhada utilizando Docker Compose para criar uma rede isolada contendo múltiplas instâncias da API gerenciadas por um balanceador de carga Nginx.

Este projeto foi desenvolvido no curso de Docker do TechEduca. Youtube: @TechEducaBr

## Arquitetura do Sistema

*   **Nginx (Porta 80):** Atua como o ponto de entrada único do sistema, distribuindo as requisições recebidas (Load Balancing) entre os nós da aplicação Node.js.
*   **Node.js (Instâncias node1, node2, node3):** Três containers independentes rodando a aplicação Express na porta interna 3000, mapeados externamente nas portas 3001, 3002 e 3003.
*   **MongoDB (Porta 27017):** Banco de dados NoSQL para persistência dos dados do sistema, utilizando volumes declarados para assegurar que as informações não sejam perdidas nos reinícios.
*   **Mongo Express (Porta 8081):** Interface web administrativa para visualização gráfica das coleções e documentos armazenados no banco de dados.

## Tecnologias e Imagens Base

*   Nginx: stable-alpine
*   Node.js: 20.3.0-alpine3.18
*   MongoDB: Customizado via Alpine 3.9
*   Mongo Express: 0.54

## Estrutura de Arquivos do Projeto

*   `public/style.css`: Estilização básica da interface.
*   `views/index.ejs`: Template do formulário de cadastro.
*   `app.js`: Arquivo principal contendo as rotas Express e a lógica de conexão com o driver do MongoDB.
*   `nginx.conf`: Arquivo de configuração de upstream e proxy reverso para o balanceamento de carga.
*   `app.dockerfile`: Configuração de build para os containers Node.js.
*   `mongodb.dockerfile`: Configuração de build para a instância do MongoDB.
*   `mongo-express.dockerfile`: Configuração de build para o console administrativo do banco.

## Como Executar o Ambiente

### 1. Clonar o repositório
Navegue até a pasta de sua preferência no terminal e execute:

git clone <url-do-seu-repositorio>
cd user-registration


### 2. Inicializar os Containers
Monte o ambiente e suba todos os serviços em segundo plano executando o comando:

docker compose up -d --build


### 3. Acessar os Serviços no Navegador
*   **Aplicação Web:** Acesse pelo endereço `http://localhost` para interagir com o formulário de cadastro.
*   **Console do Banco de Dados:** Acesse `http://localhost:8081` para verificar os registros salvos dentro do banco de dados `mydb` na coleção `users`.

## Gerenciamento do Ambiente

Para interromper o funcionamento de todos os serviços mantendo os registros salvos no banco:

docker compose down


Se desejar remover completamente os containers junto com o volume de dados do banco de dados:

docker compose down -v

