# MemyBase

**MemyBase** is part of the **MeMy Project Initiative**, an open-source ecosystem created by **Robson Martins** to help developers, startups, organizations, and enterprises build modern applications through an **AI-driven, metadata-first approach**.

Rather than requiring teams to repeatedly build CRUD layers, APIs, validation engines, relationship handlers, permissions, workflows, and backend infrastructure from scratch, MemyBase provides a dynamic runtime capable of materializing application behavior directly from metadata.

The project is built around a core belief:

> Software development should increasingly focus on describing business intent, while platforms and AI handle the repetitive implementation details.

MemyBase serves as a foundation where developers, architects, business analysts, and AI systems can collaboratively define application structures, data models, relationships, permissions, workflows, and integrations using metadata rather than hardcoded implementations.

---

## The MeMy Initiative

The MeMy Initiative exists to create open, extensible, self-hostable platforms that empower individuals and organizations to build, own, operate, and evolve their digital ecosystems without vendor lock-in.

Its mission is to combine:

* Open technologies
* Metadata-driven architectures
* AI-assisted development
* Self-hosted freedom
* Enterprise-grade scalability

into practical platforms that accelerate innovation while preserving ownership and control.

---

## Why MemyBase?

Modern applications often spend a significant portion of development effort recreating the same foundational backend capabilities:

* Data modeling
* CRUD operations
* APIs
* Relationships
* Validation
* Permissions
* Auditing
* Versioning
* Search
* Integrations

MemyBase transforms these concerns into metadata that can be interpreted dynamically by the runtime.

This enables teams to move from:

> "How do we build this backend?"

to

> "What business capability do we want to create?"

---

## Architecture in One Line

A metadata compiler, schema registry, and runtime execution engine transform declarative application definitions into fully functional APIs, validation pipelines, permissions, relationships, workflows, and integrations — without generating application-specific code.

---

## AI-Driven by Design

MemyBase is designed for a future where AI is an active participant in software development.

Developers, architects, product owners, and AI agents can collaborate to:

* Design schemas
* Create collections and relationships
* Define permissions
* Build workflows
* Configure APIs
* Generate documentation
* Manage application lifecycles

The platform acts as a structured execution layer capable of transforming human and AI intent into operational software systems.

---

## Core Concepts

### Tenant

Logical organizational boundary.

### Application

Independent business application.

### Environment

Development, testing, staging, and production isolation.

### Collection

Metadata-defined entity.

### Field

Metadata-defined attribute.

### Relationship

Reference between collections.

### Workflow

Event-driven automation definition.

### API

Automatically exposed REST and GraphQL interfaces.

---

## Key Features

### Metadata-Driven Runtime

Applications are defined entirely as metadata.

### Dynamic REST API

Schemas automatically become REST endpoints.

### Dynamic GraphQL API

Single endpoint exposing active metadata definitions.

### Multi-Tenant Architecture

Support for multiple organizations and environments.

### Schema Versioning

Safe schema evolution and activation.

### Relationship Engine

Metadata-based relationship validation and traversal.

### Validation Engine

Field constraints, validation rules, and data integrity enforcement.

### Authentication & Authorization

Support for:

* API Keys
* JWT
* OIDC
* External Identity Providers
* Role-Based Access Control (RBAC)
* Attribute-Based Access Control (ABAC)

### Audit & Versioning

Built-in auditing and historical tracking.

### Event System

Events, webhooks, workflows, and integrations.

### AI Integration

Designed to support:

* AI-assisted schema design
* Agent orchestration
* MCP servers
* Workflow automation
* Conversational application management

---

## Who Is It For?

### Developers

Build applications faster while focusing on business value.

### Startups

Accelerate MVP development and product iteration.

### Organizations

Create internal systems and operational platforms.

### Enterprises

Enable metadata-driven development and governance at scale.

### AI Builders

Provide structured backends for agents, automation, and AI-native applications.

---

## Technology Stack

* Node.js
* TypeScript
* MongoDB
* Hono
* GraphQL
* OpenAPI
* Redis
* Kubernetes
* GitOps
* Prometheus
* AI/MCP Integrations

---

## Design Principles

* AI-Assisted by Default
* Metadata Over Boilerplate
* Intent Over Implementation
* Extensibility Over Lock-In
* Ownership Over Dependency
* Open Architecture Over Closed Ecosystems
* Long-Term Evolution Over Short-Term Convenience

---

## Vision

MemyBase aims to become a universal foundation for building:

* Internal Business Systems
* SaaS Platforms
* Enterprise Applications
* API Platforms
* Data Platforms
* AI-Native Systems
* Agent Ecosystems
* Digital Operations Platforms

through a single AI-driven, metadata-powered runtime.

---

## Documentation

* `AGENTS.md` — project reference and operational guide
* `QUICKSTART.md` — local setup and onboarding
* `docs/architecture/` — architecture and design decisions
* `docs/api/` — API contracts and integrations
* `docs/adrs/` — architecture decision records
* `docs/operations/` — deployment and operational procedures

---

## Deployment

Reference deployment model:

* Kubernetes
* GitOps
* MongoDB Replica Set
* Redis
* Prometheus
* Grafana

The platform is designed to operate in cloud-native and self-hosted environments.

---

## Status

Current Stage: **MVP**

Implemented:

* Metadata Engine
* Dynamic APIs
* Multi-Tenant Runtime
* Schema Activation
* Validation Engine
* Relationship Engine
* Authentication
* Authorization
* Auditing
* Versioning
* Metrics
* Kubernetes Deployment

Planned:

* Visual Application Designer
* Workflow Builder
* MCP Server
* AI Schema Designer
* Dynamic UI Generation
* Marketplace & Extensions
* Advanced GraphQL Typing
* Distributed Worker Architecture

---

## Contributing

Contributions, discussions, bug reports, feature requests, and architectural feedback are welcome.

By submitting contributions, contributors agree that accepted contributions become part of the MemyBase project and remain subject to the repository license.

---

## License

MemyBase is distributed under the **MemyBase Source Available License (MSAL)**.

### Allowed

* Internal use
* Research
* Evaluation
* Education
* Internal development
* Internal business operations
* Internal tooling and automation
* Modifications for internal use

### Restricted Without a Commercial Agreement

* SaaS offerings
* Managed services
* Commercial hosting
* Commercial redistribution
* White-label offerings
* Resale of the software
* Redistribution of modified versions
* Commercial API services
* Commercial use on behalf of third parties
* Competing commercial products or platforms derived from MemyBase

Organizations requiring these rights must obtain a separate commercial license from the copyright holder.

See the `LICENSE` file for complete terms and conditions.

---

## Copyright

Copyright © 2026 Robson Martins

Repository:

https://github.com/robsoncombr/memybase

All Rights Reserved.

---

## Commercial Licensing

Commercial licenses, OEM agreements, hosting rights, SaaS rights, redistribution rights, and other commercial usage permissions may be available separately.

For commercial inquiries:

https://github.com/robsoncombr
