# 🎬 Projeto Filmes

Plataforma web para **catálogo e avaliação de filmes**, desenvolvida em **Laravel** com arquitetura orientada a serviços. Os usuários navegam pelo catálogo, pesquisam e filtram por gênero, e avaliam os filmes com nota de 1 a 5 e um comentário. A página inicial destaca os filmes mais bem avaliados. Os administradores gerenciam filmes, atores, diretores e usuários, e podem importar filmes em lote.

![PHP](https://img.shields.io/badge/PHP-8-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-9-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![PHPUnit](https://img.shields.io/badge/PHPUnit-27_testes-3C9CD7?style=flat-square)

---

## Funcionalidades

**Para todos os usuários**
- Catálogo de filmes com capa, descrição, gênero, diretor e ator principal
- Busca por nome, filtro por gênero e sugestão de filme aleatório
- Página "Saiba mais" com detalhes do filme e avaliações
- Destaque para os filmes com média de avaliação acima de 4

**Para usuários logados**
- Avaliação de filmes com nota de 1 a 5 e comentário
- Edição do próprio perfil

**Para administradores**
- Cadastro, edição e exclusão de filmes, atores e diretores
- Gestão de usuários
- Importação de filmes em lote via JSON, criando automaticamente os atores e diretores que ainda não existem
- Job em fila (`ProcessMovie`) que importa detalhes, elenco e capa de filmes da API do [TMDB](https://www.themoviedb.org/)

---

## Arquitetura

| Camada | Como foi feito |
|---|---|
| **Back-end** | Laravel 9 (PHP 8), seguindo MVC |
| **Repositórios** | Interfaces (`FilmesRepository`, `AtoresRepository`, `DiretoresRepository`) com implementação em Eloquent, ligadas por Service Providers |
| **API REST** | CRUD completo de filmes, atores, diretores e usuários em `/api/...` |
| **Autenticação** | Laravel Breeze (login, cadastro, recuperação de senha e verificação de e-mail) e Sanctum |
| **Autorização** | Middleware `AdminMiddleware` protege as rotas de administração |
| **Validação** | Form Requests para filmes, atores e diretores |
| **Banco de dados** | MySQL com migrations e factories (users, atores, diretores, filmes e comentários) |
| **Front-end** | Blade, JavaScript, Tailwind CSS e SCSS |
| **Testes** | 27 testes de feature com PHPUnit (filmes, atores, diretores, comentários, usuários e login) |

Os diagramas do projeto (sequência e modelo do banco no MySQL Workbench) estão em [`filmes/diagramas`](filmes/diagramas).

### Endpoints da API

| Recurso | Endpoints |
|---|---|
| Filmes | `GET /api/filmes` · `GET /api/filmes/{id}` · `POST /api/filmes` · `PUT /api/filmes/{id}` · `DELETE /api/filmes/{id}` |
| Atores | `GET /api/atores` · `GET /api/atores/{id}` · `POST /api/atores` · `PUT /api/atores/{id}` · `DELETE /api/atores/{id}` |
| Diretores | `GET /api/diretores` · `GET /api/diretores/{id}` · `POST /api/diretores` · `PUT /api/diretores/{id}` · `DELETE /api/diretores/{id}` |
| Usuários | `GET /api/users` · `GET /api/users/{id}` · `POST /api/users` · `PUT /api/users/{id}` · `DELETE /api/users/{id}` |

---

## Como rodar

**Pré-requisitos:** PHP 8, Composer e MySQL.

```bash
git clone https://github.com/vagnermagnon/Projeto_filmes.git
cd Projeto_filmes/filmes

composer install
cp .env.example .env
php artisan key:generate
```

Configure o banco no `.env` (`DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`) e rode:

```bash
php artisan migrate
php artisan serve
```

A aplicação fica disponível em http://localhost:8000. O CSS e o JavaScript já compilados estão em `public/`.

### Testes

```bash
php artisan test
```

---

## Autor

**Vagner Magnon** · [LinkedIn](https://www.linkedin.com/in/vagner-magnon/) · [GitHub](https://github.com/vagnermagnon)
