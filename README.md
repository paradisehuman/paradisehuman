# Ahmad Khojasteh

**Senior Software Engineer** · .NET · Event-driven systems · Domain-Driven Design

[LinkedIn](https://www.linkedin.com/in/ahmad-khojasteh) · [Email](mailto:paradise.human1990@gmail.com)

I have 11+ years of experience in .NET, mainly backend, across travel, fintech and e-commerce. I work at Alibaba Travels, Iran's largest online travel agency (12M+ users), as the main contributor to the platform agency operators use to sell flights, hotels, trains, visas and insurance.

## Selected work

- **AI assistant:** built and shipped an assistant for agency operators with OpenAI and .NET, including permissions, cost limits and data redaction.
- **Reliable messaging:** connected sales to orders, payments and identity over RabbitMQ, using outbox/inbox and dead-lettering.
- **Performance:** resolved production SQL timeouts by splitting 16+ EF Core queries, and cut the opening time of 500-ticket orders from ~6 s to 0.2 s (development build).
- **.NET upgrades:** moved three services to .NET 10 and 11, writing characterization tests first with Claude Code and Codex.

## Featured project: [Basketry](https://github.com/paradisehuman/basketry)

[![CI](https://github.com/paradisehuman/basketry/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/paradisehuman/basketry/actions/workflows/ci.yml)

My work code is private, so this project shows how I design and test. It is an open-source online shop in .NET 11 with Domain-Driven Design, from product to payment, shipping and returns.

- **No lost or repeated events:** a transactional outbox and an inbox keep purchases correct when RabbitMQ goes down or sends an event twice.
- **No overselling:** when 15 requests arrive at once for the last item, only one gets it.
- **Tested against the real thing:** 550+ .NET tests with 99% line coverage run on every pull request, including API tests with SQL Server and RabbitMQ in containers.
- **A UI on top:** a React app reads through GraphQL and makes changes through REST.
- **Easy to try:** `docker compose up --build` starts everything.

I build it with Claude Code, through pull requests checked by CI.

## Skills

| Area | Tools |
| --- | --- |
| Backend | C#, .NET 6–11, ASP.NET Core, EF Core, REST APIs, gRPC |
| Architecture | Microservices, event-driven architecture, DDD, CQRS, Clean Architecture |
| Data and messaging | SQL Server, Redis, RabbitMQ, MassTransit, SignalR |
| Cloud and DevOps | Microsoft Azure, Docker, Kubernetes, GitLab CI/CD, GitHub Actions |
| Testing | xUnit, SpecFlow, Selenium, Testcontainers |
| AI | Claude Code, Codex, OpenAI API |
| Frontend and other | TypeScript, Vue 3, Blazor, Go |
| Currently learning, in Basketry | Terraform, React, GraphQL |
