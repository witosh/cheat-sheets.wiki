## [Hexagonal architecture pattern - port & adapters pattern](https://www.jcommerce.pl/jpro/artykuly/porty-i-adaptery-w-praktyce)
## [Pattern: Database per service](https://microservices.io/patterns/data/database-per-service.html)

Solution types:
1. Private-tables-per-service
2. Schema-per-service
3. Database-server-per-service

The benefits:
- ensure that the services are loosely coupled (changes to one service’s database does not impact any other service),
- each service can use the type of database that is best suited to its needs (e.g. service that does text searches could use ElasticSearch).

The drawbacks: 
- implementing business transactions that span multiple services is not straightforward (Distributed transactions are best avoided because of the **CAP theorem**),
- implementing queries that join data that is now in multiple databases is challenging,
- complexity of managing multiple SQL and NoSQL databases.

Avoid the drawbacks:
- implementing transactions that span services - use the [Saga pattern](https://microservices.io/patterns/data/saga.html),
- Implementing queries that span services: [API Composition](https://microservices.io/patterns/data/api-composition.html), [Command Query Responsibility Segregation (CQRS)](https://microservices.io/patterns/data/cqrs.html)

## [Pattern: Shared database](https://microservices.io/patterns/data/shared-database.html)

The benefits:
- a developer uses familiar and straightforward ACID transactions to enforce data consistency,
- s single database is simpler to operate.

The drawbacks:
- development time coupling (coordinate schema changes with the developers of other services)
- runtime coupling (e.g. running CustomerService transaction holds a lock on the ORDER table then the OrderService will be blocked)
- single database might not satisfy the data storage and access requirements of all services.

## [Pattern: Saga](https://microservices.io/patterns/data/saga.html)

A saga is a sequence of local transactions. There are two ways of coordination sagas:
- Choreography (local transaction trigger another local transactions)
- Orchestration (an orchestrator (object) manage another local transactions)

The benefist:
- enables an application to maintain data consistency across multiple services without using distributed transactions

The drawback:
- the programming model is more complex

Issues to address:
- synchronous client request to ansynchronouse saga flow, how to determine outcome for client (3 options)

## [Pattern: Command Query Responsibility Segregation (CQRS)](https://microservices.io/patterns/data/cqrs.html)
How to implement a query that retrieves data from multiple services in a microservice architecture? See: Pattern: Database per service

The benefits:
- supports multiple denormalized views that are scalable and performan
- improved separation of concerns
- necessary in an event sourced architecture

The drawback:
- increased complexity,
- potential code duplication
- aplication lag/eventually consistent views

## [Pattern: Api Composition](https://microservices.io/patterns/data/api-composition.html)
How to implement queries in a microservice architecture? Solve the same problem as in CQRS.

The benefits:
- simple way to query data i

The drawback:
- queries would result in inefficient, in-memory joins of large datasets.

## [Pattern: Audit logging](https://microservices.io/patterns/observability/audit-logging)

# Blogs and articles
## [Top 30 system design interview questions and problems for programmers](https://medium.com/javarevisited/top-30-system-design-interview-questions-and-problems-for-programmers-417e89eadd67)
## [10 common software architectural patterns in a nutshell](https://towardsdatascience.com/10-common-software-architectural-patterns-in-a-nutshell-a0b47a1e9013)
## [Event driven microservices using spring cloud stream and web sockets](https://medium.com/codex/event-driven-microservices-using-spring-cloud-stream-and-web-sockets-ee7c8921aa4f)
## [Architektura hexagonalna - badek blog](https://www.bdabek.pl/architektura-hexagonalna/)
## [Reactive architecture with spring boot](https://reflectoring.io/reactive-architecture-with-spring-boot/)
## [System design interview basics difference between api gateway and load balancer](https://levelup.gitconnected.com/system-design-interview-basics-difference-between-api-gateway-and-load-balancer-60260b568121)