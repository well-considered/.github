# well-considered

**Well-considered** is a collection of small, focused tools for modeling
and evolving software systems with care.

The goal is not to replace frameworks or impose architectures,
but to help engineers:

- make decisions explicit
- model domains before infrastructure
- add guardrails without ceremony
- keep systems understandable over time

These tools favor:
- clarity over cleverness
- intent over abstraction
- explicit boundaries over hidden magic

## Philosophy

> Architecture should be optional until it isn’t.

Most systems do not need heavy frameworks everywhere.
They need *precision where it matters* and *boring defaults elsewhere*.

Well-considered tools are designed to be:
- small
- composable
- replaceable
- readable in one sitting

## Repositories

- **cqrs** — Guardrails for command/query
- **cqrs-messenger** Symfony messenger adapter
- **cqrs-inmemory** InMemory messenger adapter
- **domain-kit** — Lightweight primitives for modeling rich domains (planned)
- **inmemory** — In-memory infrastructure adapters for fast prototyping (planned)
- **domain-testing** — Test helpers for domain-first development (planned)
- **architecture-rules** — Static rules that protect architectural intent (planned)

## Non-goals

- No full frameworks
- No hidden infrastructure
- No magic abstractions
- No dogmatic DDD

If a tool grows too large, it has failed its purpose.


