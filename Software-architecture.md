# Architecture patterns
## [Hexagonal architecture pattern - port & adapters pattern](https://www.jcommerce.pl/jpro/artykuly/porty-i-adaptery-w-praktyce)
## [Pattern: Database per service](https://microservices.io/patterns/data/database-per-service.html)

Advantages:
- ensure that the services are loosely coupled (changes to one service’s database does not impact any other service),
- each service can use the type of database that is best suited to its needs (e.g. service that does text searches could use ElasticSearch).

Disadvantages: 
- implementing business transactions that span multiple services is not straightforward (Distributed transactions are best avoided because of the **CAP theorem**),
- implementing queries that join data that is now in multiple databases is challenging,
- complexity of managing multiple SQL and NoSQL databases.

Avoid cons:
- implementing transactions that span services - use the [Saga pattern](https://microservices.io/patterns/data/saga.html),
- Implementing queries that span services: [API Composition](https://microservices.io/patterns/data/api-composition.html), [Command Query Responsibility Segregation (CQRS)](https://microservices.io/patterns/data/cqrs.html)