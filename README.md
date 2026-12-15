# Laravel CRUD App (Em Construção)

## Visão Geral

Este projeto é um aplicativo CRUD (Create, Read, Update, Delete) simples, desenvolvido com o framework Laravel. O objetivo é permitir a gestão de registros de estudantes em um banco de dados MySQL, oferecendo uma interface para criar, ler, atualizar e excluir informações.

## O CRUD de estudantes

O recurso gerenciado pelo aplicativo são os **estudantes** (`students`). Em `routes/web.php`, a rota principal `/` exibe a página inicial (`welcome`) e as rotas do CRUD são registradas com `Route::resource('students', StudentController::class)`, que cria as rotas de listagem, criação, exibição, edição, atualização e exclusão de estudantes, atendidas por `StudentController`.

## Requisitos

Para executar este projeto, você precisará de:

- **PHP** >= 7.4
- **Composer** (gerenciador de dependências PHP)
- **MySQL** (ou outro banco de dados compatível com Laravel)

## Instalação

Siga os passos abaixo para configurar o projeto localmente:

1. Clone o repositório:

```bash
git clone https://github.com/indiamaraenes/laravel-crud-app.git
```

2. Navegue até o diretório do projeto:

```bash
cd laravel-crud-app
```

3. Instale as dependências do Composer:

```bash
composer install
```

4. Copie o arquivo `.env.example` para `.env`:

```bash
cp .env.example .env
```

5. Configure o arquivo `.env` com suas informações de banco de dados:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=seu_banco_de_dados
DB_USERNAME=seu_usuario
DB_PASSWORD=sua_senha
```

6. Gere a chave de aplicativo Laravel:

```bash
php artisan key:generate
```

7. Execute as migrações do banco de dados para criar as tabelas necessárias:

```bash
php artisan migrate
```

8. Inicie o servidor local:

```bash
php artisan serve
```

Acesse o aplicativo em [http://localhost:8000](http://localhost:8000).

## Funcionalidades

- **Criar:** Adicionar novos registros de estudantes ao banco de dados.
- **Ler:** Visualizar a lista de registros existentes.
- **Atualizar:** Editar informações de registros existentes.
- **Excluir:** Remover registros do banco de dados.

## Estrutura do Projeto

- **app/**: Contém os controladores e modelos do Laravel.
  - **Http/Controllers/**: Controladores responsáveis por lidar com as requisições.
  - **Models/**: Modelos Eloquent para interação com o banco de dados.
- **config/**: Arquivos de configuração do Laravel.
- **database/**: Migrações e seeds do banco de dados.
- **resources/**: Views Blade e arquivos de frontend.
- **routes/**: Arquivo de rotas da aplicação (`web.php`).
- **.env**: Arquivo de configuração de ambiente.
- **composer.json**: Gerenciador de dependências do projeto.

## Tecnologias Utilizadas

- **Laravel**: Framework PHP para desenvolvimento web.
- **MySQL**: Sistema de gerenciamento de banco de dados.
- **Composer**: Gerenciador de dependências PHP.
- **Blade**: Motor de templates do Laravel.

## Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para enviar pull requests ou abrir issues para reportar problemas ou sugestões de melhoria.

**Nota:** Este projeto ainda está em desenvolvimento.

## Licença

Este projeto está licenciado sob a Licença MIT.
