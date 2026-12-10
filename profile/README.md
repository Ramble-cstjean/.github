<div align="center">

# R*mble

**Organisation GitHub · [Ramble-cstjean](https://github.com/Ramble-cstjean)**

Application de clavardage pour joueurs — desktop, mobile et panneau d'administration — avec messages chiffrés de bout en bout, appels vocaux et vidéo, et un produit en ligne sur **[rmble.ca](https://rmble.ca)**.

<br />

[![Orchestration · Docker · start-all](https://img.shields.io/badge/Documentation_%26_d%C3%A9marrage-A26__5A6__04--Rambl-6366f1?style=for-the-badge&logo=docker&logoColor=white)](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl)

<br />

![Electron](https://img.shields.io/badge/Electron-191970?style=flat-square&logo=electron&logoColor=white)
![React](https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![LiveKit](https://img.shields.io/badge/LiveKit-1F1F1F?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white)

</div>

---

## Démarrer ici

Toute la stack (Docker Compose, variables d'environnement, scripts `start-all` / `stop-all` / `test-stack` / `tag-remise`, schéma d'architecture) est documentée dans le dépôt d'**orchestration** :

**→ [A26_5A6_04-Rambl](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl)** — point d'entrée du projet Rambl.

Les dépôts ci-dessous contiennent le code de chaque service ; seul `A26_5A6_04-Rambl` les assemble, en local comme sur les infras dev et prod. Pour déployer ou relancer la prod : [docs/deploiement-prod.md](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl/blob/develop/docs/deploiement-prod.md).

---

## Ce que fait Rambl

Une application **fiable** pour rester connecté pendant vos sessions de jeu en ligne, avec une architecture multiservice claire.

- **Clavardage** : serveurs, salons, messages privés, présence et temps réel, **chiffrés de bout en bout** (le serveur et les administrateurs ne lisent pas les messages).
- **Appels vocaux et vidéo** de groupe chiffrés, avec **partage d'écran** (desktop et Android).
- **Activité de jeu** : « Joue à … » et statut mobile, plusieurs jeux à la fois.
- **Sondages** avec clôture automatique et résultats publiés.
- **Portefeuille RBL et Nitro** sur une blockchain Aeternity locale (aucune valeur réelle) : Nitro débloque l'envoi de GIFs.
- **Activités communautaires** : des applications web publiées par la communauté, lancées ensemble dans un salon, avec le SDK `@rambl/activity-sdk`.

---

## Stack · aperçu

| Domaine | Technologies |
| :-- | :-- |
| **Client desktop** | Electron, React 18, TypeScript, Vite — builds Windows, macOS et Linux |
| **Client mobile** | React Native (Expo) — mêmes services que le desktop, APK publié à chaque tag de remise |
| **API REST** | Laravel 13 (PHP 8.3) : valide, lit la base et publie chaque écriture sur Redis (réponse `202`) |
| **Authentification** | Rust (Actix Web) — l'API appelle `POST /auth/v1/authorize` à chaque requête |
| **Base de données** | MariaDB 11 — source de vérité ; réplique GTID et service de sauvegarde |
| **Temps réel** | Redis (Pub/Sub) + EventBus Node.js/TypeScript (`ws`, `db-writer`, `call-signaling`) |
| **Appels** | LiveKit (SFU + TURN) ; chiffrement de bout en bout dans les clients |
| **Portefeuille** | Nœud Aeternity local, contrat Sophia `RamblEconomy`, `wallet-service` (seul à parler à la chaîne) |
| **Activités** | SDK `@rambl/activity-sdk`, protocole `postMessage`, jeton de lancement signé (JWKS), jeu Nébula |
| **Panneau admin** | React 19, Vite, Tailwind — rôle `admin` requis |
| **Routeur** | Nginx — prod `rmble.ca`, dev `dev.rmble.ca` (mTLS), limitation de débit et en-têtes de sécurité |
| **Exploitation** | GitHub Actions (CI sur chaque PR, déploiement dev sur `develop`, prod sur tag), Sentry |
| **Orchestration** | Docker Compose et scripts `.sh` / `.ps1` dans [A26_5A6_04-Rambl](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl) |

Pour le détail des flux (écriture 202 → EventBus → base + WebSocket), des ports et des prérequis, voir le README d'orchestration.

---

## Dépôts

| Rôle | Dépôt |
| :-- | :-- |
| **Orchestration** *(commencer ici)* | [A26_5A6_04-Rambl](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl) |
| Application desktop | [A26_5A6_04-Ramble-frontend](https://github.com/Ramble-cstjean/A26_5A6_04-Ramble-frontend) |
| Application mobile | [A26_5A6_04-Rambl-React-Native](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl-React-Native) |
| Panneau d'administration | [A26_5A6_04-Rambl-panneau-administateur](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl-panneau-administateur) |
| API REST | [A26_5A6_04-Rambl-api-rest](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl-api-rest) |
| Service d'authentification | [A26_5A6_04-Rambl-service-authentification](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl-service-authentification) |
| Schéma, migrations et sauvegardes (MariaDB) | [A26_5A6_04-Rambl-BD](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl-BD) |
| Bus d'événements (WebSocket, écriture en base, signalisation des appels) | [A26_5A6_04-Rambl-EventBus](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl-EventBus) |
| Serveur d'appels (SFU + TURN) | [A26_5A6_04-Rambl-LiveKit](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl-LiveKit) |
| Portefeuille RBL et Nitro (blockchain) | [A26_5A6_04-Rambl-Wallet](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl-Wallet) |
| SDK des activités communautaires et jeu Nébula | [A26_5A6_04-Rambl-Activity-SDK](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl-Activity-SDK) |
| Routeur Nginx (prod `rmble.ca` · dev `dev.rmble.ca`) | [A26_5A6_04-Rambl-Router-Nginx](https://github.com/Ramble-cstjean/A26_5A6_04-Rambl-Router-Nginx) |
| Planification (issues, vue d'ensemble en sous-modules) | [A26_5A6_04-Planning](https://github.com/Ramble-cstjean/A26_5A6_04-Planning) |

---

## En chiffres

| Dépôts | Commits | Pull requests fusionnées | Issues |
| :-: | :-: | :-: | :-: |
| **14** | **2 761** | **792** | **443** |

Relevé le 9 décembre 2026, depuis le début, sur toutes les branches de tous les dépôts de l'organisation.

---

## Équipe · CST Jean

Contributions comptées depuis le début, dans tous les dépôts de l'organisation (relevé du 9 décembre 2026) :

- **Commits** : commits uniques, sur toutes les branches. Les merges vides (qui n'apportent aucun changement) ne comptent pas.
- **Revues** : une par PR d'un autre membre. Les PR vides (aucun fichier modifié) et les revues vides (approbation sans texte ni commentaire) ne comptent pas.

| | GitHub | Commits | Revues | Total |
| :-- | :-- | --: | --: | --: |
| Xavier Boudreau | [@Xavier-Boudreau](https://github.com/Xavier-Boudreau) | 560 | 87 | **647** |
| Vincent Hottin | [@VincentHottin](https://github.com/VincentHottin) | 355 | 75 | **430** |
| Yacine Idir | [@YacineIdir](https://github.com/YacineIdir) | 708 | 74 | **782** |
| Galilée Wandji | [@GalileeWandji11](https://github.com/GalileeWandji11) | 313 | 48 | **361** |
| Christin Soulieres | [@sinistershadow18](https://github.com/sinistershadow18) | 278 | 52 | **330** |
| Henri Blanchard | [@HenriBlanchard](https://github.com/HenriBlanchard) | 268 | 23 | **291** |
| Nicolas Tremblay | [@ChimiChanga75](https://github.com/ChimiChanga75) | 213 | 43 | **256** |

Merci aussi à Jacob Bergeron (sélecteur de GIFs, contrôle 5) et à Thomas Lagacé (organisation du dépôt Planning).

---

<div align="center">

*Rambl · projet A26_5A6_04 · [Ramble-cstjean](https://github.com/Ramble-cstjean)*

</div>
