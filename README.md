# Actions
Repository for Nimbits GithubActions

## Laravel Test

`laravel-test.yml` checks Laravel projects, with or without Filament: Pint, PHPStan, tests (Pest or PHPUnit), migrations up and down, production caches and `composer audit`. The tests run against PostgreSQL.

```yaml
name: Test

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    uses: Nimbits/Actions/.github/workflows/laravel-test.yml@master
    permissions:
      contents: read
    with:
      php-version: '8.5'
```

| Input | Default |
|---|---|
| `php-version` | `8.5` |
| `php-extensions` | `intl, pdo_pgsql, redis, zip` |
| `postgres-version` | `18` |

The project needs a `.env.example`, a `phpstan.neon` and the packages `laravel/pint` and `larastan/larastan`.
