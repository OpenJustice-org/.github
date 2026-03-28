<h1 align="center">OpenJustice</h1>

<p align="center">
  <strong>An offline-first criminal justice information system for low-connectivity environments</strong>
</p>

<p align="center">
  <a href="https://github.com/OpenJustice-org/openjustice-server"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License" /></a>
  <a href="https://github.com/OpenJustice-org/openjustice-server/issues"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome" /></a>
  <a href="https://sdgs.un.org/goals/goal16"><img src="https://img.shields.io/badge/SDG-16%20Peace%2C%20Justice%20%26%20Strong%20Institutions-00689D?style=flat" alt="SDG 16" /></a>
</p>

---

## About

**OpenJustice** is an open-source Digital Public Good for digitizing justice system record management in low-connectivity environments. Starting with Sierra Leone, it is designed to be deployed in any country.

It supports the UN Sustainable Development Goal 16: Peace, Justice and Strong Institutions.

---

## Core Features

| Feature | Description |
|---------|-------------|
| **Case Management** | End-to-end criminal case lifecycle with automatic numbering and status workflows |
| **Evidence Tracking** | Chain-of-custody management with QR codes and file storage |
| **Person Records** | Suspects, victims, and witnesses with encrypted PII and biometrics support |
| **GeoCrime Analytics** | Spatial crime mapping with heatmaps, hotspot detection, and trend analysis |
| **Offline-First PWA** | Full functionality in low-connectivity environments via Service Worker and IndexedDB |
| **Inter-Agency** | REST API and webhook integration with courts, prisons, and immigration |
| **Alerts and Warrants** | Amber alerts and wanted person broadcasts |
| **RBAC and Audit** | Role-based access control with immutable audit trail |

---

## Repositories

| Repository | Description |
|-----------|-------------|
| [**openjustice-server**](https://github.com/OpenJustice-org/openjustice-server) | Backend API -- NestJS 11, Prisma, PostgreSQL (23 modules, 32 data models) |
| [**openjustice-client**](https://github.com/OpenJustice-org/openjustice-client) | Web Dashboard -- Next.js 16 PWA with 69 reusable components (shadcn/ui, Tailwind CSS, Leaflet maps) |
| [**openjustice-docs**](https://github.com/OpenJustice-org/openjustice-docs) | Official documentation -- architecture, API reference, and deployment guides |
| [**openjustice-infrastructure**](https://github.com/OpenJustice-org/openjustice-infrastructure) | Deployment -- Docker Compose, Dockerfiles, and infrastructure scripts *(coming soon)* |

---

## Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

---

## Quick Start

```bash
# Clone the server
git clone https://github.com/OpenJustice-org/openjustice-server.git

# Clone the client
git clone https://github.com/OpenJustice-org/openjustice-client.git
```

See the [documentation](https://github.com/OpenJustice-org/openjustice-docs) for full setup instructions.

---

## Designed for Low-Connectivity Environments

- **Offline-first** -- works on 2G/3G networks with automatic sync when connectivity returns
- **Configurable** -- adaptable national ID systems, legal frameworks, rank hierarchies, and offense codes
- **Multi-country** -- designed to deploy across nations with country-specific configuration

---

## Get Involved

- Report issues on the relevant repository
- Submit PRs -- contributions are welcome
- Join the conversation on GitHub Discussions

---

## Contact

For questions or partnership inquiries, reach out at bundukamarasaidu@gmail.com.

---

## License

OpenJustice is released under the [MIT License](https://opensource.org/licenses/MIT).
