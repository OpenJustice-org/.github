# Changelog

All notable changes to OpenJustice will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
- Unit tests for server: auth, audit, encryption, hashing, permissions guard, cases, persons, evidence (122 tests)
- Unit tests for client: auth context, offline storage, sync service (23 tests)
- Vitest testing framework for client with React Testing Library
- Test scripts in both client and server CI pipelines
- Secrets management guidance in production deployment docs
- IndexedDB offline cache limitation documented in DO_NO_HARM.md

### Fixed
- Offline storage entity type-to-store mapping bug (singular types like 'case' were not mapping to plural store names like 'cases')
- Removed debug `console.log(user)` leftover in sidebar component

### Changed
- Replaced template README in client (create-next-app boilerplate) with project-specific documentation
- Replaced template README in server (NestJS boilerplate) with project-specific documentation

---

## [0.1.0] - 2026-03-28

### Added - Initial Release

See [docs/07-appendices/changelog.md](docs/07-appendices/changelog.md) for the detailed initial release changelog covering all 26 backend modules, 32 database models, offline-first PWA, and governance documentation.
