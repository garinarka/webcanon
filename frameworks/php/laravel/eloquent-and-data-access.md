# Laravel Eloquent and Data Access

- Status: Proposed
- Maturity: `in-progress` (initial ORM safeguards; deeper query and transaction coverage pending)
- Scope: Eloquent models, relationships, mass assignment, and application data access
- Documentation track: Laravel 13.x
- Last reviewed: 2027-01-02

## 1. Eloquent's responsibility

Eloquent is Laravel's ORM. Models provide an object-oriented interface to database records and relationships. Eloquent behavior is framework-specific; SQL semantics, transaction guarantees, isolation levels, indexes, and engine-specific behavior belong to database knowledge.

Do not assume an ORM abstraction removes the need to understand generated queries, constraints, transactions, or the selected database engine.

## 2. Mass assignment

Eloquent protects models against mass assignment by requiring an explicit fillable/guarded policy. In Laravel 13.x, models may configure this using PHP attributes (`#[Fillable([...])]`, `#[Guarded([...])]`, or `#[Unguarded]`) alongside traditional `$fillable`/`$guarded` properties used in earlier major versions. Treat this as a defense-in-depth boundary, and avoid careless use of `#[Unguarded]`, `Model::unguard()`, or `forceFill()` with untrusted input.

- Do not pass an entire HTTP request payload to `create()`, `fill()`, or `update()`.
- Select validated fields explicitly.
- Keep authorization separate from the fillable list: a field being fillable does not mean every user may change it.
- Review nested relationship writes and administrative attributes carefully.
- Test that unexpected fields such as owner IDs, role flags, tenant IDs, or billing state cannot be modified by untrusted callers.

## 3. Relationships and query behavior

Define relationships according to actual domain ownership and database constraints. Use eager loading when a known access pattern would otherwise trigger repeated queries, but do not eagerly load large graphs without measuring the cost.

Watch for N+1 queries, accidental unbounded result sets, hidden lazy-loading behavior, and queries that omit tenant or ownership constraints. Enabling `Model::preventLazyLoading()` (commonly in non-production environments) helps surface unexpected lazy loading during development and testing. Paginate or stream large datasets according to the use case and resource limits.

A relationship method or route model binding convention is not an authorization policy. Scope queries to the caller's permitted data and enforce authorization for sensitive actions.

## 4. Persistence and consistency

Use database transactions when multiple writes must succeed or fail as one logical operation. `DB::transaction(..., $attempts)` supports automatic retries on deadlocks, so avoid placing non-idempotent external side effects inside retried transaction closures. Place transaction boundaries around the complete unit of work and consider external side effects separately; a database rollback cannot undo an already-sent email or HTTP request.

Database constraints remain important even when validation and Eloquent model rules exist. Treat unique constraints, foreign keys, nullability, and check constraints as persistence-level invariants where supported by the chosen engine.

## 5. Query safety

Prefer parameterized query-builder/Eloquent operations. Avoid concatenating untrusted input into raw SQL fragments, identifiers, ordering clauses, or expressions. When raw expressions are necessary, constrain dynamic identifiers and values explicitly and review the generated SQL.

## 6. Verification

Test mass-assignment rejection, relationship integrity, tenant scoping, authorization, query counts for critical paths, pagination, transaction rollback, and database constraints against the actual supported database engine(s).

## 7. References

- [SRC-LARAVEL-13X-ELOQUENT](../../../sources/registry.md#src-laravel-13x-eloquent)
- [SRC-LARAVEL-13X-VALIDATION](../../../sources/registry.md#src-laravel-13x-validation)
- [SRC-LARAVEL-13X-AUTHORIZATION](../../../sources/registry.md#src-laravel-13x-authorization)
- [Global web security](../../../core/web-security/README.md)
