# Blackcube GraphQL

[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue.svg)](LICENSE.md)
[![Packagist Version](https://img.shields.io/packagist/v/blackcube/graphql.svg)](https://packagist.org/packages/blackcube/graphql)

Read-only GraphQL API for Blackcube CMS. Exposes Content, Tag, Menu, Language, Parameter, Author with their relations and elastic data, plus relevance-ranked full-text search. No mutations — query API for headless frontends.

## Requirements

- PHP 8.2+

## Quickstart

```bash
composer require blackcube/graphql
```

```graphql
{
  contents(filters: { languageId: "fr" }) {
    id
    name
    slug { path }
    blocs {
      elastic {
        ... on ElasticHero { title image }
      }
    }
  }
}
```

Full-text search across published Contents and Tags, ranked by relevance:

```graphql
{
  search(query: "newsletter", pagination: { size: 10 }) {
    contents { id name slug { path } }
    tags { id name }
  }
}
```

## Integration

| Host | Wiring |
|---|---|
| Yii3 | auto-registered via config-plugin, POST route on `routePrefix` |
| Slim / PSR | `$app->add($container->get(PsrGraphqlMiddleware::class))` |
| Laravel | register `GraphqlServiceProvider`, `$middleware->append(LaravelGraphqlMiddleware::class)` |

## Getting started

graphql is not used alone. The [Yii3](https://github.com/blackcubeio/starter), [Slim](https://github.com/blackcubeio/slim-starter) and [Laravel](https://github.com/blackcubeio/laravel-starter) starters each wire the endpoint as the table above shows.

## Documentation

- [Installation](docs/installation.md) — requirements, configuration, Yii/Slim/Laravel wiring
- [Schema](docs/schema.md) — root queries, types, filters, pagination, elastic types
- [Integration](docs/integration.md) — PSR, Yii and Laravel integration
- [llm-doc/](llm-doc/index.md) for LLMs

## License

BSD-3-Clause. See [LICENSE.md](LICENSE.md).
