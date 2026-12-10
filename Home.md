# 🏠 Toit Commun

> **Des places d'hébergement d'urgence en temps réel** : les centres d'hébergement publient leurs places libres en un clic, et les maraudes et travailleurs sociaux trouvent en quelques secondes une place adaptée à la personne qu'ils accompagnent (public, nombre de personnes, animal, accès PMR), puis la réservent depuis la rue.

**Toit Commun est un projet open source** développé ticket après ticket, avec une revue de code systématique.

Le squelette fonctionne déjà de bout en bout (SQL Server → EF Core → API ASP.NET Core → back-office Blazor, avec diffusion SignalR). Les fonctionnalités manquantes sont marquées dans le code par :

```csharp
// TODO: À implémenter par le développeur (TOIT-0XX)
```

… et chaque `TOIT-0XX` correspond à une User Story détaillée dans le [Backlog](Backlog) et à une **issue GitHub** suivie sur le **kanban du projet**.

> 💡 **Toutes les structures sont fictives.** Au démarrage en développement, la base est recréée avec 7 structures de démonstration (région lyonnaise). Aucune donnée réelle sur des personnes n'est jamais utilisée.

---

## 🧱 Stack

| Couche | Techno |
|---|---|
| Back-office et recherche | Blazor Web App (.NET 8, rendu interactif serveur) |
| API | ASP.NET Core 8 (minimal APIs), Swagger |
| Temps réel | SignalR (hub `/hubs/places`) |
| Base de données | SQL Server 2022, Entity Framework Core 8 |
| Règles métier | Bibliothèque `ToitCommun.Domain` (C# pur, sans dépendance) |
| Tests | xUnit |
| Mobile (à venir) | .NET MAUI (Android, iOS) |
| Infra locale | Docker Compose |

## 🚀 Démarrage rapide

**Prérequis :** [Docker Desktop](https://www.docker.com/products/docker-desktop/) et Git. Pour développer : le [SDK .NET 8](https://dotnet.microsoft.com/download) et Visual Studio, Rider ou VS Code (voir la page wiki « Environnement .NET »).

```bash
git clone https://github.com/beezzy-coach/Toit-Commun.git
cd Toit-Commun
cp .env.example .env
docker compose up --build
```

Puis ouvrir :

| Service | URL |
|---|---|
| 🖥️ Back-office et recherche (Blazor) | http://localhost:5080 |
| 📘 API — doc interactive (Swagger) | http://localhost:5000/swagger |
| 🔌 API — santé | http://localhost:5000/health |
| 🔎 API — recherche | http://localhost:5000/api/recherche?public=Familles&personnes=3&animal=false&pmr=false |
| 🗄️ SQL Server | `localhost,1433` — utilisateur `sa`, mot de passe dans `.env` (Azure Data Studio, SSMS ou Rider) |

> ℹ️ Sur Mac Apple Silicon, activez « Use Rosetta for x86_64/amd64 emulation » dans Docker Desktop pour l'image SQL Server.

### Sans Docker pour le code (recommandé pour développer)

```bash
# Terminal 1 — SQL Server seul
docker compose up sqlserver

# Terminal 2 — API (recrée la base de démo au démarrage)
dotnet run --project src/ToitCommun.Api

# Terminal 3 — back-office Blazor
dotnet run --project src/ToitCommun.Web
```

Ou ouvrez `ToitCommun.sln` dans Visual Studio / Rider et lancez `ToitCommun.Api` et `ToitCommun.Web` ensemble (démarrage multiple).

### Commandes utiles

```bash
dotnet build                                  # compile toute la solution
dotnet test                                   # tests xUnit
dotnet format                                 # met le code au format de .editorconfig
dotnet ef migrations add <Nom> -p src/ToitCommun.Api   # nouvelle migration (après TOIT-016)
docker compose down -v                        # tout arrêter ET effacer la base
```

## ✅ Ce qui est déjà fait / 🚧 ce qui reste à faire

| Fonctionnalité | État |
|---|---|
| Docker Compose (SQL Server, API, back-office) | ✅ |
| Domaine : structures, réservations, recherche multicritère, distances, références courtes | ✅ (tri à affiner : TOIT-006, TOIT-007) |
| EF Core + seed de démonstration | ✅ (`EnsureCreated` : migrations à faire, TOIT-016) |
| `GET /api/structures`, `GET /api/recherche`, `PUT /api/structures/{id}/places` + diffusion SignalR | ✅ |
| Back-office Blazor : recherche, mise à jour des places | ✅ (partiel) |
| Réservation, arrivée, expiration | 🚧 TOIT-004, TOIT-005, TOIT-008, TOIT-009 |
| Temps réel dans le back-office | 🚧 TOIT-011, TOIT-012, TOIT-045 |
| Application mobile .NET MAUI | 🚧 TOIT-013 à TOIT-015, TOIT-033 |
| Authentification et rôles | 🚧 TOIT-030, TOIT-031 |
| CI, tests d'intégration, déploiement Azure | 🚧 TOIT-020, TOIT-021, TOIT-029 |

## 💬 Communication

L'équipe échange dans **[Discussions](https://github.com/beezzy-coach/Toit-Commun/discussions)** (annonces, questions techniques, entraide, idées, points hebdo, sondages). Commencez par le message de bienvenue épinglé et présentez-vous ! Les règles d'usage sont dans [Contribuer](Contribuer).

## 🤝 Contribuer

Lisez [Contribuer](Contribuer), choisissez un ticket 🟢 dans la colonne **À faire** du kanban et lancez-vous !

## 📄 Licence

MIT.
