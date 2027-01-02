# PHP Framework Ecosystems

- Status: Proposed
- Maturity: `in-progress` (initial Laravel module established)
- Scope: Framework-specific knowledge for PHP web projects
- Last reviewed: 2027-01-02

## Module map

| Framework | Module | Coverage |
|---|---|---|
| Laravel | [Laravel 13.x](./laravel/README.md) | Initial version-aware framework baseline |
| Symfony | Planned | Not yet researched |

PHP language semantics remain defined by the [PHP Language Ecosystem](../../languages/php/README.md). Framework modules may impose narrower PHP version requirements, but must not redefine PHP behavior.

## Boundaries

- Composer dependency resolution belongs to the package-management ecosystem.
- Laravel first-party packages and third-party packages require their own compatibility and source records.
- Database engine behavior belongs to database modules; Laravel's ORM integration belongs here.
- Web-server and PHP-FPM configuration belong to infrastructure modules.
- Project-specific choices belong in project profiles.

## Related documents

- [Framework Ecosystems](../README.md)
- [PHP Language Ecosystem](../../languages/php/README.md)
- [Library and Ecosystem Knowledge](../../libraries/README.md)
