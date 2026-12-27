# project-healthcare-mobile-flutter

Liberu Health — Flutter + Dart iOS/Android mobile client consuming Liberu Health APIs.

> **Status:** Provisioned application host repository. See the [implementation roadmap](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/IMPLEMENTATION-PLAN.md) and [clinical safety & regulatory assurance](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/SAFETY-AND-REGULATORY.md) before writing production code.

## Host References

- **Boilerplate foundation:** [`project-boilerplate-mobile-flutter`](https://github.com/liberusoftware/project-boilerplate-mobile-flutter)
- **Technology specification:** [Wayfinder / Technology Spec](https://github.com/liberusoftware/documentation/blob/main/projects/wayfinders/mobile-flutter.md)

## Liberu Health Product Offerings

- **Liberu Clinical** — patient records, consultations, appointments, diagnoses, observations, allergies, medication history, prescriptions, investigations, referrals, care plans and clinical documents (first delivery).
- **Liberu Hospital** — admissions, patient administration, wards, beds, transfers, theatres, emergency care, nursing workflows, discharge and hospital operations.
- **Liberu Pharmacy** — prescriptions, clinical/legal checks, dispensing, stock, procurement, controlled-drug governance, reconciliation and patient counselling.
- **Liberu Pharma** — medicinal product data, formulations, manufacturing, batch genealogy, quality, regulatory affairs, pharmacovigilance, distribution and cold chain.
- **Liberu Laboratory** — orders, specimens, accessioning, workflows, quality controls, results, authorisation and reporting.
- **Liberu Patient** — patient-facing records, appointments, communications, consent, care plans and approved self-service.
- **Liberu Doctor** — clinician workspace, consultations, task queues, prescribing workflows, results and referrals.
- **Liberu Health ERP** — finance, procurement, workforce, assets, inventory, contracts, reporting and governance.

## Documentation & Specifications

- [Liberu Health Overview](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/README.md)
- [Product & Functional Scope](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/HEALTHCARE.md)
- [Platform Architecture & Domain Boundaries](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/ARCHITECTURE.md)
- [Technology Implementation Specifications](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/TECHNOLOGY-IMPLEMENTATION.md)
- [Clinical Safety, Security & Regulatory Approach](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/SAFETY-AND-REGULATORY.md)
- [Implementation Roadmap & Release Gates](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/IMPLEMENTATION-PLAN.md)
- [Repository & Technology Host Plan](https://github.com/liberusoftware/documentation/blob/main/projects/healthcare/REPOSITORIES.md)
- [All Liberu Products & Technologies](https://github.com/liberusoftware/documentation/blob/main/TECHNOLOGIES.md)
- [Project Repositories by Presentation](https://github.com/liberusoftware/documentation/blob/main/projects/REPOSITORIES.md)

## Liberu Health Technology Repositories

| Technology | Repository | Role |
| --- | --- | --- |
| Laravel Filament | [`project-healthcare-laravel-php-filament`](https://github.com/liberusoftware/project-healthcare-laravel-php-filament) | Laravel + Filament 5 + Livewire 4 clinical administration and operations host (starting with Liberu Clinical). |
| Laravel Api | [`project-healthcare-laravel-api`](https://github.com/liberusoftware/project-healthcare-laravel-api) | Laravel 13 + PHP 8.5 shared OpenAPI 3.1 / FHIR R4 API backend for Liberu Health clients. |
| Laravel Inertia React | [`project-healthcare-laravel-inertia-react`](https://github.com/liberusoftware/project-healthcare-laravel-inertia-react) | Laravel + Inertia 3 + React 19.2 clinician and operations workspace. |
| Laravel Inertia Vue | [`project-healthcare-laravel-inertia-vue`](https://github.com/liberusoftware/project-healthcare-laravel-inertia-vue) | Laravel + Inertia 3 + Vue 3 clinician and operations workspace. |
| Laravel Rust | [`project-healthcare-laravel-rust`](https://github.com/liberusoftware/project-healthcare-laravel-rust) | Full-stack Laravel Rust (Axum/Tokio/SQLx + Inertia 3 + Filament) healthcare host. |
| Laravel Go | [`project-healthcare-laravel-go`](https://github.com/liberusoftware/project-healthcare-laravel-go) | Full-stack Laravel Go (net/http/Chi/pgx + Inertia 3 + Filament) healthcare host. |
| Next React | [`project-healthcare-next-react`](https://github.com/liberusoftware/project-healthcare-next-react) | Independent Next.js + React web application consuming Liberu Health APIs. |
| Nuxt Vue | [`project-healthcare-nuxt-vue`](https://github.com/liberusoftware/project-healthcare-nuxt-vue) | Independent Nuxt 4 + Vue SSR web application consuming Liberu Health APIs. |
| Mobile React | [`project-healthcare-mobile-react`](https://github.com/liberusoftware/project-healthcare-mobile-react) | React Native + Expo iOS/Android mobile client consuming Liberu Health APIs. |
| Mobile Flutter | [`project-healthcare-mobile-flutter`](https://github.com/liberusoftware/project-healthcare-mobile-flutter) | Flutter + Dart iOS/Android mobile client consuming Liberu Health APIs. |
| Dart Mobile | [`project-healthcare-dart-mobile`](https://github.com/liberusoftware/project-healthcare-dart-mobile) | Separately versioned Dart mobile host consuming Liberu Health APIs. |
| Dart Desktop | [`project-healthcare-dart-desktop`](https://github.com/liberusoftware/project-healthcare-dart-desktop) | Dart desktop operations/workstation host consuming Liberu Health APIs. |
