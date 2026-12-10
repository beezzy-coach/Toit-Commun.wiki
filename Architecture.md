# Architecture technique — Toit Commun

## 1. Vue d'ensemble

```
┌───────────────────────┐  HTTP/JSON   ┌─────────────────────────┐  EF Core  ┌──────────────┐
│ ToitCommun.Web        │ ───────────▶ │ ToitCommun.Api          │ ────────▶ │ SQL Server   │
│ Blazor (serveur) :5080│ ◀─ SignalR ─ │ ASP.NET Core 8   :5000  │           │ 2022  :1433  │
└───────────────────────┘  (TOIT-011)  │  • minimal APIs         │           └──────────────┘
┌───────────────────────┐              │  • hub /hubs/places     │
│ ToitCommun.Mobile     │ ───────────▶ │  • Swagger              │
│ .NET MAUI (TOIT-013)  │              └────────────┬────────────┘
└───────────────────────┘                           │ référence
                                           ┌────────┴────────┐
                                           │ToitCommun.Domain│  règles métier pures (testées par xUnit)
                                           └─────────────────┘
```

## 2. Solution

| Projet | Rôle |
|---|---|
| `src/ToitCommun.Domain` | Entités (`Structure`, `Reservation`), règles (`RecherchePlaces`, `Geo`, `References`). Aucune dépendance. |
| `src/ToitCommun.Api` | Minimal APIs, EF Core (`ToitCommunDbContext`), seed, hub SignalR. |
| `src/ToitCommun.Web` | Blazor Web App : recherche et mise à jour des places, via `ApiClient`. |
| `tests/ToitCommun.Tests` | Tests xUnit du domaine. |

## 3. Modèle de données

| Table | Colonnes principales |
|---|---|
| `Structures` | Id, Nom, Ville, Adresse, Latitude, Longitude, Telephone, Public, AccepteAnimaux, AccesPmr, Capacite, PlacesLibres, DerniereMiseAJour |
| `Reservations` | Id, StructureId, NombrePersonnes, Reference (unique), ReserveePar, CreeeLe, ExpireLe, Statut |

## 4. API REST

| Méthode | Route | Description |
|---|---|---|
| GET | `/health` | État de l'API et de la base |
| GET | `/api/structures` | Toutes les structures |
| GET | `/api/structures/{id}` | Détail (TOIT-001) |
| PUT | `/api/structures/{id}/places` | Mise à jour des places libres + diffusion SignalR |
| GET | `/api/recherche?public=&personnes=&animal=&pmr=&lat=&lon=` | Recherche multicritère |
| POST | `/api/reservations` | Réservation (TOIT-004) |
| Hub | `/hubs/places` | Événement client `PlacesMisesAJour(StructureDto)` |

## 5. Configuration

`appsettings.json` (valeurs de dev) surchargé par les variables d'environnement de `docker-compose.yml` : `ConnectionStrings__ToitCommun`, `Reservations__DureeMinutes`, `Api__BaseUrl`.

## 6. Stratégie de tests

- Règles métier testées dans `tests/ToitCommun.Tests` (xUnit) ; un test lié à un ticket non fait porte `Skip = "TOIT-0XX : à implémenter"`.
- Tests d'intégration de l'API : TOIT-021 ; tests de composants Blazor : TOIT-043.
