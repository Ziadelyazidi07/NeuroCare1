# 🧠 neuroCare — Observance thérapeutique et pré-dépistage pour seniors

![React Native](https://img.shields.io/badge/React%20Native-Expo%20SDK%2058-000020?logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5%20%C2%B7%20Java%2021-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python%203.11-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?logo=docker&logoColor=white)

> Application mobile **offline-first** qui aide un senior à suivre ses traitements, avec la **voix d'un proche**
> pour les rappels, et qui donne à l'aidant familial un tableau de bord en temps réel et des outils de
> pré-dépistage validés. Interface **français / arabe** (droite-à-gauche complet), rappels en darija.
>
> 🏆 **Finaliste du Nexus HealthTech Hackathon.**

---

## 1. Contexte & problématique

Au Maroc, de nombreux seniors vivent avec plusieurs traitements chroniques, souvent loin de leurs enfants.
Les oublis de prise sont fréquents, les signes d'alerte (tension, saturation, humeur, mémoire) sont repérés tard,
et les applications existantes sont pensées pour des utilisateurs jeunes, francophones et connectés.

**Objectif :** une application simple pour le senior (un écran, un gros bouton « C'est fait »), utile pour
l'aidant (suivi en temps réel, rapport PDF pour le médecin), qui fonctionne sans réseau et **ne pose jamais de
diagnostic**.

## 2. Architecture technique

```mermaid
flowchart LR
    subgraph Mobile["Application mobile (Expo / React Native)"]
      S[Espace senior<br/>token d'appareil]
      A[Espace aidant<br/>JWT]
      M[Modules 2 à 6<br/>100 % sur le téléphone]
    end
    S & A -->|REST /api/v1| B[Backend Spring Boot 3.5]
    A <-->|WebSocket STOMP /ws| B
    B --> PG[(PostgreSQL 16<br/>Flyway)]
    B --> MO[(MinIO<br/>audios signés)]
    B -->|X-Internal-Key| AU[Audio service<br/>FastAPI · synthèse vocale]
    M -.synchronisation optionnelle.-> AS[Assistant service<br/>Spring Boot · base de connaissances]
```

**Principes de conception**

- **Architecture hexagonale** par module backend (`api/`, `domain/`, `application/`, `infrastructure/`), DTO en
  `record` Java, erreurs au format RFC 7807.
- **Sécurité** : JWT + refresh token haché (SHA-256, rotation par famille) pour l'aidant, token d'appareil pour le
  senior, appairage par code à 6 chiffres, consentements explicites (loi marocaine 09-08), journal d'audit.
- **Fiabilité des rappels** : moteur planifié avec ShedLock (une seule instance active), Resilience4j,
  confirmation idempotente.
- **Offline-first** : les modules de pré-dépistage stockent tout sur le téléphone ; un mode démo complet tourne
  sans serveur.
- **Éthique vérifiée par les tests** : chaque écran, réponse d'API et PDF porte la mention de non-diagnostic, en
  français et en arabe.

## 3. Stack utilisée

| Couche | Technologies |
|---|---|
| Mobile | Expo SDK 58, React Native, React 19, TypeScript, Expo Router, expo-secure-store, expo-audio, expo-notifications, STOMP.js, EAS Build / Update |
| Backend | Spring Boot 3.5, Java 21, Spring Security, Flyway, WebSocket STOMP, ShedLock, Resilience4j, MapStruct, OpenPDF, springdoc (OpenAPI) |
| Services | FastAPI (audio), Spring Boot (assistant santé) |
| Données | PostgreSQL 16, MinIO |
| DevOps & qualité | Docker Compose, Testcontainers, Jest + React Native Testing Library, ESLint |

## 4. Fonctionnalités clés

| # | Module | Ce qu'il fait |
|---|---|---|
| 1 | **Rappels & Suivi** | Rappels avec la voix enregistrée d'un proche, bouton « C'est fait », tableau de bord aidant en temps réel, rapport PDF, mini-jeu de mémoire |
| 2 | **Saturation SpO₂** | Seuils standard ou BPCO, alertes orange et rouge, appel direct au 15 / 141 |
| 3 | **Santé mentale** | Mini-GDS puis GDS-15 (échelle gériatrique de dépression) |
| 4 | **Diabète** | Score FINDRISC (risque à 10 ans) et repérage des signes d'hyperglycémie |
| 5 | **Tension artérielle** | Seuils d'urgence et de vigilance, protocole d'automesure sur 3 jours |
| 6 | **Alzheimer & Mémoire** | Observation des « 4 A » et jeu des 4 mots en FR / AR / darija, indice de vigilance à deux issues |
| + | **Assistant Santé** | Fiches courtes sourcées (OMS, HAS, ESC, FID), recherche tolérante en français, arabe, darija et arabizi |

Accessibilité de l'espace senior : police ≥ 24, boutons ≥ 64 dp, contraste ≥ 7:1, thème « contraste élevé ».

## 5. Installation rapide

**Prérequis :** Docker Desktop, Node.js 20+, Expo Go sur un téléphone (ou un émulateur).

```bash
git clone https://github.com/Ziadelyazidi07/NeuroCare1.git neurocare
cd neurocare/infra
cp .env.example .env              # renseigner les secrets ; SPRING_PROFILES_ACTIVE=demo pour les données fictives
docker compose up -d --build      # PostgreSQL, MinIO, backend, audio-service, assistant-service

cd ../mobile
npm install
npx expo start                    # scanner le QR code avec Expo Go
```

L'adresse du serveur se règle dans l'application (écran d'accueil → « Serveur »). Les détails sont dans
[`mobile/README.md`](mobile/README.md) et le scénario de démonstration de 3 minutes dans [`docs/demo.md`](docs/demo.md).

**Tests**

```bash
cd backend && ./mvnw test                          # backend (Testcontainers : Docker requis)
cd mobile && npx tsc --noEmit && npm run lint && npx jest
```

## 6. Structure du dépôt

```
neurocare/
├── mobile/                      Application Expo (espaces senior / aidant, 6 modules, i18n FR/AR)
├── backend/                     API Spring Boot (/api/v1), migrations Flyway
├── audio-service/               Synthèse vocale interne (FastAPI)
├── services/assistant-service/  Base de connaissances de l'Assistant Santé
├── infra/                       docker-compose.yml + .env.example
├── docs/                        Démo, cahier des charges initial
├── pitch/                       Supports du hackathon
└── CAHIER_DES_CHARGES.md        Spécification complète
```

> ⚕️ neuroCare est un outil de suivi et de pré-dépistage. Il ne constitue pas un diagnostic médical et ne remplace
> pas un médecin.
