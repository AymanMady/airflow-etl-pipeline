# Engineering notes

Short reference notes on the data-engineering practices applied (or worth
applying) in this project. Each note is self-contained.

- [Idempotent loads](idempotent-loads.md) — running a load twice must not change the result
- [Slowly changing dimensions (type 2)](scd-type-2.md) — keeping history of dimension attributes
- [Testing data pipelines](testing-data-pipelines.md) — unit, integration and data tests
- [Late-arriving data](late-arriving-data.md) — event time, watermarks and corrections
- [Table grain](table-grain.md) — declare what one row means before writing any SQL
- [Partitioning](partitioning.md) — choosing partition keys for lakes and warehouses
- [dbt tests](dbt-tests.md) — generic, singular and unit tests and where to put them
- [Medallion architecture](medallion-architecture.md) — bronze, silver and gold layers
- [Logging in pipelines](logging-in-pipelines.md) — logs that help at 3 a.m.
- [Orchestration best practices](orchestration-best-practices.md) — designing DAGs that are easy to operate
- [Surrogate keys](surrogate-keys.md) — why and how to generate warehouse keys
- [Handling personal data](pii-handling.md) — minimisation, pseudonymisation and access
- [Data contracts](data-contracts.md) — agreeing on schema and semantics with producers
- [CI for data projects](ci-for-data-projects.md) — what to run on every pull request
- [SQL style guide](sql-style-guide.md) — conventions for readable queries
- [Time zones](timezones.md) — storing and converting timestamps correctly
- [dbt model layering](dbt-model-layers.md) — staging, intermediate and marts and what belongs in each
- [Spark join strategies](spark-join-strategies.md) — broadcast, sort-merge and shuffle hash joins
- [Window functions cheat sheet](window-functions.md) — common analytical patterns
- [Incremental loading](incremental-loading.md) — high-water marks and their pitfalls
