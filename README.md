# sync

An early-stage Symfony 6.2 project that models a book catalogue with Doctrine ORM. So far it contains the data model and its migration, plus a Docker development setup. There are no controllers, routes or sync logic yet.

**Built on** the [Symfony 6.2](https://symfony.com) skeleton (MIT). The entities, repositories, migration and Docker configuration are my own.

## Data model

| Entity      | Fields | Relations |
|-------------|--------|-----------|
| `Book`      | title  | many-to-one `Category`; many-to-many `Author`, `Publisher` |
| `Author`    | name   | many-to-many `Book`, `Publisher` |
| `Publisher` | name   | many-to-many `Book`, `Author` |
| `Category`  | name   | self-referencing tree (`parent` / `subCategories`); one-to-many `Book` |

Entities use PHP 8 attribute mapping. The migration `Version20230109161647` creates the tables and the `author_book`, `author_publisher` and `publisher_book` join tables.

## Stack

PHP 8.1+, Symfony 6.2, Doctrine ORM and Migrations, MySQL 8, Docker Compose (PHP 8.2-FPM, Nginx, MySQL).

## Running locally

```bash
docker compose up -d --build        # Nginx on :8000
docker compose exec app composer install
docker compose exec app php bin/console doctrine:migrations:migrate
```

Put real database credentials in `.env.local` (not committed).

## Structure

```
src/Entity/        Book, Author, Publisher, Category
src/Repository/    Doctrine repositories
migrations/        schema migration
docker-compose/    Nginx and MySQL config
```
