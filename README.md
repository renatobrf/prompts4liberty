```text
  ┌───────────┐
  │  >_ P4L   │
  └───────────┘
```

# Prompts 4 Liberty

Prompts4Liberty is Renato Barufi's evolving working library for exploring technology, software architecture, and AI. It brings together prompts, assessments, solution designs, modernization plans, service concepts, data models, and lightweight demos across different domains.

The repository is a collection of practical references and discussion starters rather than a single software product or polished implementation. Its material is written in English and Portuguese.

## Contents

### Project and architecture library

The [`library/`](library/) directory groups studies and artifacts by project or domain:

- [`library/apliance-repair-one/`](library/apliance-repair-one/) - appliance repair use cases, architecture assessment material, and a SQL schema
- [`library/gateway-one/`](library/gateway-one/) - payment services, API gateways, integrations, data platforms, hybrid cloud, and operational demos
- [`library/gov-one/`](library/gov-one/) - government technology context, platform assessments, and hardware architecture comparisons
- [`library/insurance-one/`](library/insurance-one/) - insurance architecture, AWS planning, fraud prevention, service design, and data models
- [`library/monitoring-one/`](library/monitoring-one/) - observability architecture, monitoring tools, log analysis, event management, and AI-assisted operations
- [`library/open-wings/`](library/open-wings/) - cloud architecture, security planning, technology decisions, AWS budgeting, and scalable services
- [`library/retail-one/`](library/retail-one/) - retail operations, WMS, integrations, DDD, fulfillment, inventory, and logistics
- [`library/university-one/`](library/university-one/) - university solution and data architecture studies, context material, and an HTML artifact

Templates:

- [`library/apliance-repair-one/demo-legacy-erp`](library/apliance-repair-one/demo-legacy-erp.html)
- [`library/gateway-one/sistema-confianca`](library/gateway-one/sistema-confianca.html)
- [`library/gateway-one/sistema-integracao`](library/gateway-one/sistema-integracao.html)
- [`library/gateway-one/sistema-vitrine-operacao`](library/gateway-one/sistema-vitrine-operacao.html)
- [`library/gateway-one/demo-vitrine-operacoes`](library/gateway-one/demo-vitrine-operacoes.html) - dashboard

Some entry points:

- [Software Architecture for Insurance on AWS](library/insurance-one/software-architecture-insurance-aws-cloud.md)
- [Payment Gateway Software Architecture](library/gateway-one/gateway-pagamentos-arquitetura-software.md)
- [Kong Gateway Assessment](library/gateway-one/assessment-kong-gateway.md)
- [DB2 Historical Data Lake Assessment](library/gateway-one/assessment-datalake.md)
- [OpenTelemetry Assessment](library/monitoring-one/assessment-openTelemetry.md)
- [Manhattan WMS Assessment](library/retail-one/assessment-manhattan-wms.md)
- [Scalable Microservices Architecture](library/open-wings/software-architecture.md)
- [University Solution Architecture](library/university-one/solution-architecture-1st-analysis.md)

The retail collection also includes detailed logistics service concepts in [`library/retail-one/logistics/`](library/retail-one/logistics/), covering stock balancing, fulfillment, regional inventory, pickup, reverse logistics, and delivery operations.

### Articles and prompt explorations

The [`blog/`](blog/) directory contains articles and explorations on AI and software architecture, business and coaching, application development, and technology:

- [AI Architect Specialist](blog/ai-architect-specialist.md)
- [Business One Series](blog/business-one-series.md)
- [Business Coaching](blog/business_coaching.md)
- [Weather Application](blog/app_weather.md)

## How to use this repository

Browse a project folder for domain-specific references, or start with one of the entry points above. Documents are generally self-contained and may include architecture diagrams or proposals, assessments, prompts, SQL schemas, and HTML demos.

## Author

[Renato Barufi](https://www.linkedin.com/in/renato-barufi-a2a7ab130/) - Solution Architect and AI Specialist

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for ways to provide feedback, suggest improvements, or collaborate on new material.
