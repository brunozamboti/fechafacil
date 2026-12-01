# FechaFácil

O FechaFácil é uma aplicação web criada como projeto final do **Programa Transforma Futuros (2026)**. A proposta é ajudar na organização da rotina de caixa, reunindo o registro de movimentações e a conferência dos valores no fechamento.

O projeto foi desenvolvido com React no frontend, Java e Spring Boot no backend e MySQL para armazenamento dos dados.

**[Acessar a aplicação](https://fechafacil-nine.vercel.app)**

## Sobre o projeto

Durante a operação de um caixa, é preciso acompanhar o valor inicial, as entradas, saídas, sangrias e reforços. No fim do período, essas movimentações precisam ser consideradas para conferir o dinheiro disponível.

O FechaFácil reúne esse fluxo em uma aplicação: o usuário registra as movimentações, consulta o valor esperado e informa o total contado para visualizar a diferença.

O projeto também está relacionado à **ODS 8 — Trabalho Decente e Crescimento Econômico**, por explorar o uso da tecnologia como apoio a uma atividade comum no comércio.

## Demonstração

### Dashboard
![Dashboard do FechaFácil](docs/images/dashboard.png)

### Movimentações
![Movimentações do FechaFácil](docs/images/movimentacoes.png)

### Fechamento de caixa
![Fechamento de caixa do FechaFácil](docs/images/fechamento.png)

## Funcionalidades

- Cadastro e gerenciamento de caixas.
- Abertura de sessões de caixa com valor inicial.
- Registro de entradas, saídas, sangrias e reforços.
- Consulta e gerenciamento de movimentações.
- Cálculo do valor esperado no fechamento.
- Registro do valor contado e cálculo da diferença.
- Histórico de fechamentos.
- Contador de notas e moedas integrado à conferência.

## Tecnologias utilizadas

**Frontend**
- React
- JavaScript
- Vite
- HTML e CSS
- Fetch API

**Backend**
- Java 21
- Spring Boot
- Spring Web MVC
- Spring Data JPA
- Maven

**Banco de dados e publicação**
- MySQL
- Vercel (frontend)
- Render (backend)
- Aiven (banco de dados)

## Como o sistema está organizado

O repositório está dividido em três partes principais:

```text
fechafacil/
├── backend/     # API REST em Java e Spring Boot
├── database/    # Scripts SQL e arquivos de modelagem
├── frontend/    # Interface em React e Vite
└── README.md
```

A comunicação acontece entre o frontend React e a API REST. No backend, as responsabilidades são organizadas nas camadas Controller, Service e Repository, com persistência feita pelo Spring Data JPA no MySQL.

## Executar localmente

### Pré-requisitos

- Java 21
- Node.js e npm
- MySQL
- Git

### 1. Clonar o repositório

```bash
git clone https://github.com/brunozamboti/fechafacil.git
cd fechafacil
```

### 2. Criar o banco de dados

Com o MySQL iniciado, execute os scripts nesta ordem:

1. `database/scripts/01-criar-banco.sql`
2. `database/scripts/02-criar-tabelas.sql`

O backend está configurado para validar a estrutura existente do banco ao iniciar.

### 3. Configurar e iniciar o backend

As configurações de conexão possuem estes valores padrão:

- URL: `jdbc:mysql://localhost:3306/fechafacil`
- Usuário: `root`
- Senha: vazia

Se necessário, configure as variáveis de ambiente `DB_URL`, `DB_USERNAME` e `DB_PASSWORD`.

No Windows, abra um terminal na pasta `backend` e execute:

```powershell
.\mvnw.cmd spring-boot:run
```

O backend inicia, por padrão, em `http://localhost:8080`.

### 4. Iniciar o frontend

Em outro terminal, acesse a pasta `frontend`:

```bash
npm install
npm run dev
```

O Vite disponibiliza a aplicação, normalmente, em `http://localhost:5173`.

O frontend utiliza a variável `VITE_API_URL` para definir o endereço da API. Quando ela não está configurada, utiliza `http://localhost:8080`.

## Aplicação publicada

- **Frontend:** [fechafacil-nine.vercel.app](https://fechafacil-nine.vercel.app)
- **Backend:** [fechafacil-backend.onrender.com](https://fechafacil-backend.onrender.com)

## Limitações e próximos passos

Esta versão foi desenvolvida como um MVP acadêmico. Ela ainda não possui autenticação ou separação de dados por usuário, portanto não deve ser considerada pronta para uso comercial com dados reais.

Alguns pontos que podem ser trabalhados em futuras versões:

- Implementar autenticação e controle de acesso.
- Separar os dados por usuário ou estabelecimento.
- Ampliar as validações e o tratamento de erros.
- Fortalecer as regras de negócio no backend.
- Adicionar e ampliar os testes automatizados.

## Autor

**Bruno Zamboti**

Projeto final do Programa Transforma Futuros — 2026.
