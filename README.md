Gerenciador Financeiro
Um sistema simples e eficaz para gerenciamento de finanças pessoais, permitindo o registro e a categorização de receitas e despesas.

📝 Visão Geral
O objetivo deste projeto é fornecer uma ferramenta intuitiva para que os usuários possam ter um controle claro sobre suas finanças, acompanhar seus gastos, entender suas fontes de renda e visualizar um resumo de sua saúde financeira.

✨ Funcionalidades (MVP)
Autenticação de Usuário: Sistema seguro de cadastro e login.

Gerenciamento de Contas: Crie e gerencie múltiplas contas (ex: Carteira, Conta Corrente, Cartão de Crédito).

Registro de Transações: Adicione facilmente novas receitas e despesas.

Categorização: Crie categorias personalizadas para organizar suas transações (ex: Alimentação, Transporte, Salário).

Dashboard Intuitivo: Tenha uma visão rápida do seu saldo total e um resumo das movimentações do mês.

Extrato Detalhado: Liste e filtre todas as suas transações por período ou conta.

Para uma lista completa de funcionalidades e regras de negócio, consulte a Documentação do Projeto.

🛠️ Stack de Tecnologias
Este projeto é construído com uma arquitetura moderna, separando o frontend do backend.

Backend:

Java 17+

Spring Boot 3+

Spring Security (para autenticação JWT)

JPA / Hibernate (para persistência de dados)

Maven (gerenciador de dependências)

Frontend:

Angular 16+

TypeScript

Tailwind CSS (para estilização)

Banco de Dados:

PostgreSQL 14+

Infraestrutura:

Docker (para ambiente de desenvolvimento)

🚀 Como Executar o Projeto Localmente
Siga os passos abaixo para configurar e rodar a aplicação no seu ambiente local.

Pré-requisitos
Git

Java (JDK) 17 ou superior

Node.js 18 ou superior

Docker e Docker Compose

1. Clonar o Repositório
   git clone [https://github.com/seu-usuario/gerenciador-financeiro.git](https://github.com/seu-usuario/gerenciador-financeiro.git)
   cd gerenciador-financeiro

2. Configurar o Ambiente
   Banco de Dados (com Docker)
   Na raiz do projeto, inicie o container do PostgreSQL:

docker-compose up -d

Isso irá criar e iniciar um banco de dados PostgreSQL com as configurações definidas no arquivo docker-compose.yml.

Backend (Spring Boot)
Navegue até a pasta do backend.

Crie uma cópia do arquivo de configuração de ambiente:

Renomeie application.properties.example para application.properties.

Ajuste as variáveis de ambiente no arquivo application.properties se necessário (as configurações padrão devem funcionar com o Docker Compose).

Execute a aplicação:

# Dentro da pasta do backend
./mvnw spring-boot:run

O servidor backend estará rodando em http://localhost:8080.

Frontend (Angular)
Navegue até a pasta do frontend.

Instale as dependências:

# Dentro da pasta do frontend
npm install

Inicie o servidor de desenvolvimento:

ng serve

A aplicação estará acessível em http://localhost:4200.

📚 Documentação
Toda a documentação de planejamento, arquitetura e requisitos do projeto está localizada na pasta /docs.

Requisitos Funcionais

Arquitetura do Sistema

Especificação da API

🧑‍💻 Autor
Amilton

Feito com ❤️ para ajudar a organizar a vida financeira.