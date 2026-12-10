# Backlog Toit Commun

Chaque User Story correspond à une **issue GitHub** suivie sur le kanban du projet. Le niveau est donné par la pastille : 🟢 débutant · 🟡 intermédiaire · 🔴 avancé. Une story qui dépend d'une autre reste dans la colonne **Backlog** du kanban tant que la première n'est pas terminée.

> Ajoutez ici toute nouvelle story (même format), puis créez l'issue correspondante.

## 🟢 Débutant

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| TOIT-001 | API — Détail d'une structure | backend | — |
| TOIT-002 | Page « Introuvable » du back-office | frontend | — |
| TOIT-003 | Affichage mobile du back-office | frontend, ux/ui | — |
| TOIT-005 | API — Confirmer l'arrivée de la personne | backend | TOIT-004 |
| TOIT-006 | Trier les résultats : données fraîches d'abord | backend | — |
| TOIT-010 | Rechercher autour de ma position | frontend | — |
| TOIT-019 | Filtrer la recherche en SQL | backend, base de données | — |
| TOIT-023 | Lien « Itinéraire » vers la structure | frontend | — |
| TOIT-025 | Exporter les places du soir en CSV | backend | — |
| TOIT-032 | Administration des structures | frontend, backend | TOIT-030 |
| TOIT-034 | Audit d'accessibilité RGAA du back-office | ux/ui, tests & qualité | — |
| TOIT-035 | Maquettes graphiques (web et mobile) | ux/ui, analyse fonctionnelle | — |
| TOIT-038 | Limiter le débit des appels | cybersécurité, backend | — |
| TOIT-039 | Glossaire et cahier des charges : relecture | documentation, analyse fonctionnelle | — |
| TOIT-040 | Animer le kanban et la définition de « terminé » | gestion de projet | — |
| TOIT-041 | Documentation OpenAPI soignée | backend, documentation | — |
| TOIT-043 | Tests de composants Blazor avec bUnit | tests & qualité, frontend | — |
| TOIT-047 | Afficher les heures en heure de Paris | frontend | — |
| TOIT-050 | Message d'erreur clair si l'API est injoignable | frontend, ux/ui | — |

## 🟡 Intermédiaire

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| TOIT-004 | API — Réserver une place pour 2 heures | backend | — |
| TOIT-007 | Affiner la compatibilité des publics | backend, analyse fonctionnelle | — |
| TOIT-008 | Bouton « Réserver » dans les résultats | frontend | TOIT-004 |
| TOIT-009 | Expiration automatique des réservations | backend | TOIT-004 |
| TOIT-011 | Mises à jour en direct dans le back-office (SignalR) | frontend, temps réel | — |
| TOIT-012 | Groupes SignalR par ville | backend, temps réel | TOIT-011 |
| TOIT-013 | Créer l'application mobile .NET MAUI (lecture) | mobile | — |
| TOIT-015 | Application mobile : réserver et partager la référence | mobile | TOIT-013 |
| TOIT-016 | Passer aux migrations EF Core | base de données, backend | — |
| TOIT-017 | Éviter les écrasements concurrents (concurrence optimiste) | base de données, backend | TOIT-016 |
| TOIT-018 | Historiser les mises à jour de places | backend, base de données | TOIT-016 |
| TOIT-020 | Intégration continue GitHub Actions (.NET) | devops, tests & qualité | — |
| TOIT-021 | Tests d'intégration de l'API | tests & qualité, backend | — |
| TOIT-022 | Carte des places disponibles | frontend, géomatique | — |
| TOIT-026 | Fiches d'accueil multilingues | frontend, documentation | TOIT-008 |
| TOIT-028 | Audit RGPD et minimisation des données | cybersécurité, analyse fonctionnelle, documentation | — |
| TOIT-030 | API — Authentification JWT et rôles | backend, cybersécurité | — |
| TOIT-031 | Back-office — Connexion et fiche de MA structure | frontend, cybersécurité | TOIT-030 |
| TOIT-036 | Journaux structurés et contrôles de santé | devops, backend | — |
| TOIT-042 | Importer l'annuaire des structures (CSV) | backend, data | TOIT-032 |
| TOIT-044 | Analyse de code et style | tests & qualité, devops | TOIT-020 |
| TOIT-045 | Prévenir la structure de l'arrivée d'une personne | backend, frontend, temps réel | TOIT-005 |
| TOIT-046 | Images Docker optimisées et compose de production | devops, cloud | TOIT-020 |
| TOIT-049 | Versionner l'API | backend, architecture | — |

## 🔴 Avancé

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| TOIT-014 | Application mobile : mode hors ligne et synchronisation | mobile, architecture | TOIT-013 |
| TOIT-024 | Tableau de bord des besoins pour les collectivités | data, frontend, backend | TOIT-030 |
| TOIT-027 | Module d'orientation vers un logement durable | backend, analyse fonctionnelle | TOIT-028 |
| TOIT-029 | Déploiement sur Azure (infrastructure as code) | cloud, devops | TOIT-020 |
| TOIT-033 | Prévenir les maraudes quand une place se libère | mobile, backend, temps réel | TOIT-013 |
| TOIT-037 | Observabilité OpenTelemetry | devops, architecture | TOIT-036 |
| TOIT-048 | Interopérabilité avec le SI-SIAO | api & intégration, architecture | TOIT-028 |

## Détail des stories

### 🟢 TOIT-001 — API — Détail d'une structure

**Niveau :** 🟢 débutant

**User Story**
> En tant que **développeur du back-office**, je veux obtenir une structure par son identifiant, afin d'afficher sa fiche.

**Critères d'acceptation**
- [ ] `GET /api/structures/{id}` renvoie la structure (`StructureDto`) ou `404` (ProblemDetails en français).
- [ ] Test d'intégration couvrant les deux cas (après TOIT-021) ou test unitaire du mapping.

**Fichiers concernés :** `src/ToitCommun.Api/Endpoints/StructuresEndpoints.cs`
**💡 Indices :** `db.Structures.Include(s => s.Reservations).FirstOrDefaultAsync(...)`.


### 🟢 TOIT-002 — Page « Introuvable » du back-office

**Niveau :** 🟢 débutant

**User Story**
> En tant que **utilisateur**, je veux voir une page claire quand l'adresse n'existe pas, afin de retrouver mon chemin.

**Critères d'acceptation**
- [ ] Composant `NotFound` du Router : « Cette page n'existe pas » + liens vers la recherche et l'accueil.
- [ ] Le menu et le pied de page restent visibles.

**Fichiers concernés :** `src/ToitCommun.Web/Components/Routes.razor`, `Components/Pages/` 
**💡 Indices :** élément `<NotFound>` du `Router` et `LayoutView`.


### 🟢 TOIT-003 — Affichage mobile du back-office

**Niveau :** 🟢 débutant

**User Story**
> En tant que **maraude dans la rue**, je veux utiliser la recherche sur mon téléphone, afin de trouver une place sans ordinateur.

**Critères d'acceptation**
- [ ] Sous 640 px : menu replié, résultats en cartes pleine largeur, boutons de 44 px minimum.
- [ ] Aucun défilement horizontal à 360 px.

**Fichiers concernés :** `src/ToitCommun.Web/wwwroot/app.css`, `Components/Layout/MainLayout.razor`


### 🟡 TOIT-004 — API — Réserver une place pour 2 heures

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **maraude**, je veux réserver une place depuis la rue, afin que la personne soit attendue en arrivant.

**Critères d'acceptation**
- [ ] `POST /api/reservations` crée une réservation « EnAttente » avec une référence courte (`References.Nouvelle`).
- [ ] `409 Conflict` s'il ne reste pas assez de places disponibles ; `ExpireLe` = maintenant + `Reservations:DureeMinutes`.
- [ ] La mise à jour est diffusée sur le hub SignalR ; tests unitaires de la règle de disponibilité.

**Fichiers concernés :** `src/ToitCommun.Api/Endpoints/ReservationsEndpoints.cs`
**💡 Indices :** lisez les options avec `IOptions<T>` ou `IConfiguration`.


### 🟢 TOIT-005 — API — Confirmer l'arrivée de la personne

**Niveau :** 🟢 débutant · **Dépend de :** TOIT-004

**User Story**
> En tant que **agent d'accueil**, je veux indiquer qu'une personne est arrivée avec sa référence, afin de libérer la réservation et décompter la place.

**Critères d'acceptation**
- [ ] `POST /api/reservations/{reference}/arrivee` : statut « Arrivee », `PlacesLibres` diminue du nombre de personnes.
- [ ] Référence inconnue → `404` ; réservation expirée → `409`.

**Fichiers concernés :** `src/ToitCommun.Api/Endpoints/ReservationsEndpoints.cs`


### 🟢 TOIT-006 — Trier les résultats : données fraîches d'abord

**Niveau :** 🟢 débutant

**User Story**
> En tant que **travailleur social**, je veux voir d'abord les places dont l'information est récente, afin d'éviter les déplacements inutiles.

**Critères d'acceptation**
- [ ] Ordre : données fraîches, puis distance, puis nombre de places (règle R-05).
- [ ] Le test `Les_donnees_fraiches_passent_avant_les_donnees_anciennes` n'est plus ignoré et passe.

**Fichiers concernés :** `src/ToitCommun.Domain/Recherche.cs`, `tests/ToitCommun.Tests/RecherchePlacesTests.cs`
**💡 Indices :** `OrderBy(...).ThenBy(...)`.


### 🟡 TOIT-007 — Affiner la compatibilité des publics

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **travailleur social**, je veux que les règles d'accueil reflètent la réalité des structures, afin de ne pas envoyer quelqu'un là où il sera refusé.

**Critères d'acceptation**
- [ ] Règles validées avec le métier et écrites dans le Cahier des charges (femme seule avec enfants, jeunes majeurs…).
- [ ] `PublicCompatible` mise à jour ; un test par règle (`[Theory]` + `[InlineData]`).

**Fichiers concernés :** `src/ToitCommun.Domain/Recherche.cs`, `tests/`


### 🟡 TOIT-008 — Bouton « Réserver » dans les résultats

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-004

**User Story**
> En tant que **maraude**, je veux réserver en un clic depuis les résultats, afin de gagner du temps.

**Critères d'acceptation**
- [ ] Bouton « Réserver » → confirmation (nombre de personnes, équipe) → affichage de la référence en grand.
- [ ] Message clair si la place a été prise entre-temps (409).

**Fichiers concernés :** `src/ToitCommun.Web/Components/Pages/Recherche.razor`, `Services/ApiClient.cs`


### 🟡 TOIT-009 — Expiration automatique des réservations

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-004

**User Story**
> En tant que **agent d'accueil**, je veux que les places réservées mais non occupées soient libérées automatiquement, afin de ne pas perdre de lits.

**Critères d'acceptation**
- [ ] `BackgroundService` toutes les minutes : réservations dépassées → « Expiree », diffusion SignalR.
- [ ] Horloge injectable (`TimeProvider`) pour tester sans attendre ; tests unitaires.

**Fichiers concernés :** `src/ToitCommun.Api/Services/ExpirationReservations.cs` (à créer), `Program.cs`
**💡 Indices :** `TimeProvider` existe depuis .NET 8.


### 🟢 TOIT-010 — Rechercher autour de ma position

**Niveau :** 🟢 débutant

**User Story**
> En tant que **maraude**, je veux trier les places selon ma position actuelle, afin d'orienter la personne vers le lieu le plus proche.

**Critères d'acceptation**
- [ ] Bouton « Utiliser ma position » (géolocalisation du navigateur via JS interop).
- [ ] Distances affichées ; refus de géolocalisation géré proprement.

**Fichiers concernés :** `src/ToitCommun.Web/Components/Pages/Recherche.razor`, `wwwroot/` (script JS)
**💡 Indices :** `IJSRuntime.InvokeAsync`.


### 🟡 TOIT-011 — Mises à jour en direct dans le back-office (SignalR)

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **coordinateur du 115**, je veux voir les places changer en direct sans recharger, afin d'avoir une vision juste à tout instant.

**Critères d'acceptation**
- [ ] Le composant se connecte à `/hubs/places` (`Microsoft.AspNetCore.SignalR.Client`) et met à jour la ligne concernée.
- [ ] Reconnexion automatique ; indicateur « En direct / Déconnecté ».

**Fichiers concernés :** `src/ToitCommun.Web/Components/Pages/Structures.razor`, `ToitCommun.Web.csproj`
**💡 Indices :** `HubConnectionBuilder().WithAutomaticReconnect()`.


### 🟡 TOIT-012 — Groupes SignalR par ville

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-011

**User Story**
> En tant que **maraude**, je veux ne recevoir que les mises à jour de ma zone, afin de ne pas être noyé d'informations.

**Critères d'acceptation**
- [ ] Méthodes `RejoindreVille` / `QuitterVille` sur le hub ; diffusion au groupe de la ville de la structure.
- [ ] Test de la logique de groupes.

**Fichiers concernés :** `src/ToitCommun.Api/Hubs/PlacesHub.cs`, `Endpoints/StructuresEndpoints.cs`


### 🟡 TOIT-013 — Créer l'application mobile .NET MAUI (lecture)

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **maraude**, je veux une application sur mon téléphone, afin de chercher une place même en pleine rue.

**Critères d'acceptation**
- [ ] Nouveau projet `src/ToitCommun.Mobile` (.NET MAUI, Android + iOS) ajouté à la solution.
- [ ] Écran « Rechercher » appelant l'API ; liste des résultats ; bouton « Appeler ».
- [ ] Le projet MAUI est exclu de la CI Linux (documenté dans le wiki).

**Fichiers concernés :** `src/ToitCommun.Mobile/` (à créer), `ToitCommun.sln`
**💡 Indices :** `dotnet workload install maui` ; voir la page wiki « Environnement .NET ».


### 🔴 TOIT-014 — Application mobile : mode hors ligne et synchronisation

**Niveau :** 🔴 avancé · **Dépend de :** TOIT-013

**User Story**
> En tant que **maraude**, je veux consulter les dernières places connues sans réseau, afin de travailler dans les zones mal couvertes.

**Critères d'acceptation**
- [ ] Cache local SQLite des structures ; date de dernière synchronisation affichée.
- [ ] Réservations faites hors ligne mises en file et envoyées au retour du réseau (conflits gérés).

**Fichiers concernés :** `src/ToitCommun.Mobile/`


### 🟡 TOIT-015 — Application mobile : réserver et partager la référence

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-013

**User Story**
> En tant que **maraude**, je veux réserver depuis l'application et envoyer la référence par SMS, afin que la personne la présente à l'accueil.

**Critères d'acceptation**
- [ ] Réservation depuis le détail d'une structure ; partage natif de la référence et de l'adresse.

**Fichiers concernés :** `src/ToitCommun.Mobile/`


### 🟡 TOIT-016 — Passer aux migrations EF Core

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **administrateur**, je veux faire évoluer la base sans perdre les données, afin de pouvoir mettre l'outil en production.

**Critères d'acceptation**
- [ ] Migration `Initial` générée (`dotnet ef migrations add Initial`) ; `MigrateAsync()` au démarrage.
- [ ] Le seed ne supprime plus la base : il n'insère que si elle est vide.
- [ ] Procédure documentée dans le wiki.

**Fichiers concernés :** `src/ToitCommun.Api/Data/`, `Program.cs`
**💡 Indices :** `dotnet tool install --global dotnet-ef`.


### 🟡 TOIT-017 — Éviter les écrasements concurrents (concurrence optimiste)

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-016

**User Story**
> En tant que **agent d'accueil**, je veux que deux mises à jour simultanées ne s'écrasent pas, afin que le nombre de places reste juste.

**Critères d'acceptation**
- [ ] Colonne `rowversion` sur `Structure` ; `DbUpdateConcurrencyException` → `409` avec la valeur actuelle.
- [ ] Test démontrant le conflit.

**Fichiers concernés :** `src/ToitCommun.Api/Data/ToitCommunDbContext.cs`, `Domain/Structure.cs`


### 🟡 TOIT-018 — Historiser les mises à jour de places

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-016

**User Story**
> En tant que **coordinateur du 115**, je veux savoir qui a changé le nombre de places et quand, afin de comprendre les écarts.

**Critères d'acceptation**
- [ ] Table `HistoriquePlaces` (structure, avant, après, auteur, date) ; écrite à chaque `PUT .../places`.
- [ ] `GET /api/structures/{id}/historique` (20 dernières entrées).

**Fichiers concernés :** `src/ToitCommun.Api/`


### 🟢 TOIT-019 — Filtrer la recherche en SQL

**Niveau :** 🟢 débutant

**User Story**
> En tant que **administrateur**, je veux que la recherche reste rapide avec des centaines de structures, afin de répondre en moins d'une seconde.

**Critères d'acceptation**
- [ ] Filtres public / animaux / PMR appliqués dans la requête EF Core (pas en mémoire).
- [ ] Même résultat qu'avant (tests).

**Fichiers concernés :** `src/ToitCommun.Api/Endpoints/RechercheEndpoints.cs`
**💡 Indices :** vérifiez le SQL généré avec `ToQueryString()`.


### 🟡 TOIT-020 — Intégration continue GitHub Actions (.NET)

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **équipe**, je veux que chaque PR soit compilée et testée automatiquement, afin de ne jamais casser `main`.

**Critères d'acceptation**
- [ ] Workflow : `dotnet restore`, `dotnet build --no-restore -warnaserror`, `dotnet test` (hors MAUI).
- [ ] Rapport de couverture publié en artefact ; badge dans le README.

**Fichiers concernés :** `.github/workflows/ci.yml` (à créer)
**💡 Indices :** `actions/setup-dotnet@v4`.


### 🟡 TOIT-021 — Tests d'intégration de l'API

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **équipe**, je veux tester l'API de bout en bout avec une vraie base, afin de détecter les erreurs de mapping et de requêtes.

**Critères d'acceptation**
- [ ] Projet de tests avec `WebApplicationFactory<Program>` et SQL Server via Testcontainers.
- [ ] Tests : santé, liste, recherche, mise à jour des places (200, 400, 404).

**Fichiers concernés :** `tests/ToitCommun.Api.Tests/` (à créer)
**💡 Indices :** la classe `Program` est déjà rendue publique pour cela.


### 🟡 TOIT-022 — Carte des places disponibles

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **coordinateur du 115**, je veux voir les structures sur une carte colorée selon les places, afin d'avoir une vue d'ensemble du territoire.

**Critères d'acceptation**
- [ ] Carte Leaflet (JS interop) ; pastille verte / orange / grise selon les places ; popup avec téléphone.
- [ ] Attribution OpenStreetMap affichée.

**Fichiers concernés :** `src/ToitCommun.Web/Components/Pages/Carte.razor` (à créer), `wwwroot/`


### 🟢 TOIT-023 — Lien « Itinéraire » vers la structure

**Niveau :** 🟢 débutant

**User Story**
> En tant que **maraude**, je veux ouvrir l'itinéraire vers la structure, afin d'y accompagner la personne.

**Critères d'acceptation**
- [ ] Lien vers une application de cartographie (géo-URI ou OpenStreetMap) avec les coordonnées de la structure.

**Fichiers concernés :** `src/ToitCommun.Web/Components/Pages/Recherche.razor`


### 🔴 TOIT-024 — Tableau de bord des besoins pour les collectivités

**Niveau :** 🔴 avancé · **Dépend de :** TOIT-030

**User Story**
> En tant que **collectivité**, je veux connaître les besoins non pourvus par public et par soir, afin d'adapter l'offre d'hébergement.

**Critères d'acceptation**
- [ ] Journal anonyme des recherches (critères, nombre de résultats, sans aucune donnée personnelle).
- [ ] Indicateurs : taux de recherches sans résultat par public, taux d'occupation par structure, tendances sur 3 mois.
- [ ] Page réservée au rôle « admin ».

**Fichiers concernés :** `src/ToitCommun.Api/`, `src/ToitCommun.Web/`


### 🟢 TOIT-025 — Exporter les places du soir en CSV

**Niveau :** 🟢 débutant

**User Story**
> En tant que **coordinateur du 115**, je veux exporter l'état des places, afin de l'envoyer à la préfecture.

**Critères d'acceptation**
- [ ] `GET /api/structures/export.csv` (séparateur `;`, UTF-8 avec BOM pour Excel).

**Fichiers concernés :** `src/ToitCommun.Api/Endpoints/StructuresEndpoints.cs`


### 🟡 TOIT-026 — Fiches d'accueil multilingues

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-008

**User Story**
> En tant que **personne accueillie non francophone**, je veux une fiche d'orientation dans ma langue, afin de comprendre où je vais et ce que je dois dire à l'accueil.

**Critères d'acceptation**
- [ ] Fiche imprimable / affichable (adresse, référence, consignes) en 5 langues (ressources `.resx`).
- [ ] Traductions relues par des personnes qui parlent la langue.

**Fichiers concernés :** `src/ToitCommun.Web/`
**💡 Indices :** localisation ASP.NET Core (`IStringLocalizer`).


### 🔴 TOIT-027 — Module d'orientation vers un logement durable

**Niveau :** 🔴 avancé · **Dépend de :** TOIT-028

**User Story**
> En tant que **travailleur social**, je veux suivre les démarches de sortie vers un logement, afin que l'hébergement d'urgence reste une étape.

**Critères d'acceptation**
- [ ] Analyse des besoins avec des professionnels (comptes rendus dans le wiki) avant tout développement.
- [ ] Proposition de modèle de données et d'écrans, validée en Discussions.

**Fichiers concernés :** wiki, `src/`


### 🟡 TOIT-028 — Audit RGPD et minimisation des données

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **délégué à la protection des données**, je veux vérifier qu'aucune donnée personnelle superflue n'est collectée, afin de protéger des personnes vulnérables.

**Critères d'acceptation**
- [ ] Registre de traitement rédigé dans le wiki ; durées de conservation définies.
- [ ] Purge automatique des réservations de plus de 30 jours (statistiques agrégées conservées).

**Fichiers concernés :** wiki, `src/ToitCommun.Api/`


### 🔴 TOIT-029 — Déploiement sur Azure (infrastructure as code)

**Niveau :** 🔴 avancé · **Dépend de :** TOIT-020

**User Story**
> En tant que **administrateur**, je veux déployer Toit Commun sur Azure de façon reproductible, afin de l'ouvrir à un premier territoire.

**Critères d'acceptation**
- [ ] Fichiers Bicep : App Service (API + Web), Azure SQL, Azure SignalR Service, Key Vault pour les secrets.
- [ ] Workflow de déploiement manuel (`workflow_dispatch`) ; estimation de coût mensuelle dans le wiki.

**Fichiers concernés :** `infra/` (à créer), `.github/workflows/`


### 🟡 TOIT-030 — API — Authentification JWT et rôles

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **administrateur**, je veux que chacun n'agisse que selon son rôle, afin d'éviter les erreurs et les abus.

**Critères d'acceptation**
- [ ] Rôles : « maraude » (rechercher, réserver), « structure » (mettre à jour SES places), « admin ».
- [ ] Politiques d'autorisation sur chaque endpoint ; une structure ne peut pas modifier celles des autres (tests 403).

**Fichiers concernés :** `src/ToitCommun.Api/Program.cs`, `Endpoints/`
**💡 Indices :** `AddAuthentication().AddJwtBearer()` et `RequireAuthorization(...)`.


### 🟡 TOIT-031 — Back-office — Connexion et fiche de MA structure

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-030

**User Story**
> En tant que **agent d'accueil**, je veux me connecter et ne voir que ma structure, afin de mettre à jour mes places sans risque d'erreur.

**Critères d'acceptation**
- [ ] Page de connexion ; jeton stocké côté serveur (circuit Blazor) ; déconnexion.
- [ ] Page « Mes places » simplifiée : un gros compteur +/−.

**Fichiers concernés :** `src/ToitCommun.Web/`


### 🟢 TOIT-032 — Administration des structures

**Niveau :** 🟢 débutant · **Dépend de :** TOIT-030

**User Story**
> En tant que **administrateur**, je veux ajouter ou modifier une structure, afin de tenir l'annuaire à jour.

**Critères d'acceptation**
- [ ] CRUD `/api/structures` (rôle admin) avec validation (capacité > 0, téléphone au bon format).
- [ ] Formulaire `EditForm` avec `DataAnnotationsValidator`.

**Fichiers concernés :** `src/ToitCommun.Api/Endpoints/StructuresEndpoints.cs`, `src/ToitCommun.Web/Components/Pages/`


### 🔴 TOIT-033 — Prévenir les maraudes quand une place se libère

**Niveau :** 🔴 avancé · **Dépend de :** TOIT-013

**User Story**
> En tant que **maraude**, je veux être notifié quand une place correspondant à ma recherche se libère, afin de ne pas rappeler toutes les 10 minutes.

**Critères d'acceptation**
- [ ] « Veille » enregistrée sur des critères, valable 3 h ; notification push (application mobile) à la libération.

**Fichiers concernés :** `src/ToitCommun.Api/`, `src/ToitCommun.Mobile/`


### 🟢 TOIT-034 — Audit d'accessibilité RGAA du back-office

**Niveau :** 🟢 débutant

**User Story**
> En tant que **agent d'accueil malvoyant**, je veux utiliser le back-office au clavier et au lecteur d'écran, afin de faire mon travail comme mes collègues.

**Critères d'acceptation**
- [ ] Audit des 3 pages, corrections bloquantes ; boutons +/− annoncés correctement ; résultats dans le wiki.

**Fichiers concernés :** `src/ToitCommun.Web/`


### 🟢 TOIT-035 — Maquettes graphiques (web et mobile)

**Niveau :** 🟢 débutant

**User Story**
> En tant que **équipe**, je veux des maquettes adaptées à l'usage de nuit et en mobilité, afin de guider le développement.

**Critères d'acceptation**
- [ ] Entretiens ou personas documentés ; maquettes (Figma ou Penpot) : recherche, réservation, mise à jour des places.
- [ ] Mode sombre étudié (usage de nuit) ; présentation en Discussions.

**Fichiers concernés :** wiki, page Maquettes


### 🟡 TOIT-036 — Journaux structurés et contrôles de santé

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **administrateur**, je veux des journaux exploitables et un contrôle de santé complet, afin de surveiller le service la nuit.

**Critères d'acceptation**
- [ ] Serilog (sortie JSON) avec identifiant de corrélation ; aucune donnée personnelle dans les journaux.
- [ ] `AddHealthChecks()` : base SQL et hub SignalR ; endpoint `/health` enrichi.

**Fichiers concernés :** `src/ToitCommun.Api/Program.cs`


### 🔴 TOIT-037 — Observabilité OpenTelemetry

**Niveau :** 🔴 avancé · **Dépend de :** TOIT-036

**User Story**
> En tant que **administrateur**, je veux suivre les temps de réponse et les erreurs, afin de détecter un problème avant les utilisateurs.

**Critères d'acceptation**
- [ ] Traces et métriques OpenTelemetry (ASP.NET Core, EF Core, SignalR) ; exporteur OTLP.
- [ ] Aspire Dashboard ou Jaeger dans docker-compose pour visualiser en local.

**Fichiers concernés :** `src/ToitCommun.Api/`, `docker-compose.yml`


### 🟢 TOIT-038 — Limiter le débit des appels

**Niveau :** 🟢 débutant

**User Story**
> En tant que **administrateur**, je veux que l'API résiste aux abus, afin de rester disponible pour les équipes de terrain.

**Critères d'acceptation**
- [ ] Middleware `RateLimiter` de .NET 8 : fenêtre glissante par utilisateur ou IP ; `429` explicite.

**Fichiers concernés :** `src/ToitCommun.Api/Program.cs`


### 🟢 TOIT-039 — Glossaire et cahier des charges : relecture

**Niveau :** 🟢 débutant

**User Story**
> En tant que **nouvel arrivant**, je veux comprendre le vocabulaire de l'hébergement d'urgence (115, SIAO, CHU, maraude), afin de prendre des tickets métier.

**Critères d'acceptation**
- [ ] Glossaire d'au moins 15 termes dans le Cahier des charges ; chaque règle R-0x illustrée d'un exemple.

**Fichiers concernés :** wiki, page Cahier des charges


### 🟢 TOIT-040 — Animer le kanban et la définition de « terminé »

**Niveau :** 🟢 débutant

**User Story**
> En tant que **équipe**, je veux des règles de fonctionnement claires, afin de travailler ensemble sans friction.

**Critères d'acceptation**
- [ ] Définitions de « prêt » et « terminé » dans le wiki ; revue du backlog ; premier point hebdo dans Discussions.

**Fichiers concernés :** wiki, kanban


### 🟢 TOIT-041 — Documentation OpenAPI soignée

**Niveau :** 🟢 débutant

**User Story**
> En tant que **développeur externe**, je veux une documentation d'API claire avec des exemples, afin d'intégrer Toit Commun à d'autres outils.

**Critères d'acceptation**
- [ ] `WithSummary`, `WithDescription` et exemples sur chaque endpoint ; commentaires XML inclus dans Swagger.

**Fichiers concernés :** `src/ToitCommun.Api/Endpoints/`, `ToitCommun.Api.csproj`
**💡 Indices :** `<GenerateDocumentationFile>true</GenerateDocumentationFile>`.


### 🟡 TOIT-042 — Importer l'annuaire des structures (CSV)

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-032

**User Story**
> En tant que **administrateur**, je veux importer la liste des structures d'un département, afin de démarrer sans tout ressaisir.

**Critères d'acceptation**
- [ ] Import CSV avec aperçu, détection des doublons (nom + adresse) et rapport d'erreurs ligne par ligne.
- [ ] Géocodage des adresses (API Adresse) pour les structures sans coordonnées.

**Fichiers concernés :** `src/ToitCommun.Api/Endpoints/` (à créer)


### 🟢 TOIT-043 — Tests de composants Blazor avec bUnit

**Niveau :** 🟢 débutant

**User Story**
> En tant que **équipe**, je veux tester les composants Blazor sans navigateur, afin de sécuriser l'interface.

**Critères d'acceptation**
- [ ] Projet `tests/ToitCommun.Web.Tests` (bUnit) ; tests de `Structures.razor` (+/− et bornes) avec un faux `ApiClient`.

**Fichiers concernés :** `tests/ToitCommun.Web.Tests/` (à créer)
**💡 Indices :** extraire une interface `IApiClient` facilite les faux.


### 🟡 TOIT-044 — Analyse de code et style

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-020

**User Story**
> En tant que **équipe**, je veux un style de code homogène vérifié automatiquement, afin de faciliter les revues.

**Critères d'acceptation**
- [ ] Analyseurs .NET activés (`AnalysisLevel` latest-recommended) ; `dotnet format --verify-no-changes` en CI.
- [ ] Avertissements existants corrigés ou justifiés.

**Fichiers concernés :** `Directory.Build.props`, `.editorconfig`, `.github/workflows/`


### 🟡 TOIT-045 — Prévenir la structure de l'arrivée d'une personne

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-005

**User Story**
> En tant que **agent d'accueil**, je veux être averti en direct d'une réservation pour ma structure, afin de préparer l'accueil.

**Critères d'acceptation**
- [ ] Notification dans le back-office de la structure (SignalR) avec nombre de personnes, référence et heure limite.
- [ ] Bouton « Arrivée confirmée » relié à TOIT-005.

**Fichiers concernés :** `src/ToitCommun.Api/Hubs/`, `src/ToitCommun.Web/`


### 🟡 TOIT-046 — Images Docker optimisées et compose de production

**Niveau :** 🟡 intermédiaire · **Dépend de :** TOIT-020

**User Story**
> En tant que **administrateur**, je veux des images légères et un fichier de déploiement simple, afin d'installer Toit Commun sur un serveur.

**Critères d'acceptation**
- [ ] Images « chiseled » non-root ; `docker-compose.prod.yml` ; publication sur GitHub Container Registry à chaque tag.

**Fichiers concernés :** `src/*/Dockerfile`, `.github/workflows/`


### 🟢 TOIT-047 — Afficher les heures en heure de Paris

**Niveau :** 🟢 débutant

**User Story**
> En tant que **agent d'accueil**, je veux voir l'heure de mise à jour en heure locale quelle que soit la configuration du serveur, afin d'éviter les erreurs.

**Critères d'acceptation**
- [ ] Conversion explicite vers le fuseau `Europe/Paris` (pas `ToLocalTime()` du serveur) ; « il y a 20 min » en plus de l'heure.

**Fichiers concernés :** `src/ToitCommun.Web/Components/Pages/Structures.razor`
**💡 Indices :** `TimeZoneInfo.FindSystemTimeZoneById("Europe/Paris")`.


### 🔴 TOIT-048 — Interopérabilité avec le SI-SIAO

**Niveau :** 🔴 avancé · **Dépend de :** TOIT-028

**User Story**
> En tant que **coordinateur du 115**, je veux éviter la double saisie avec le système d'information national, afin de faire gagner du temps aux équipes.

**Critères d'acceptation**
- [ ] Étude des possibilités d'échange (formats, API, conventions) documentée dans le wiki.
- [ ] Prototype d'export dans le format retenu, derrière une interface.

**Fichiers concernés :** wiki, `src/ToitCommun.Api/`
**💡 Indices :** commencez par une étude : aucune intégration sans accord des parties prenantes.


### 🟡 TOIT-049 — Versionner l'API

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **développeur de l'application mobile**, je veux que les évolutions de l'API ne cassent pas les applications déjà installées, afin d'éviter les mises à jour forcées.

**Critères d'acceptation**
- [ ] Préfixe `/api/v1` ; groupe de routes par version ; stratégie de dépréciation documentée.

**Fichiers concernés :** `src/ToitCommun.Api/Endpoints/`


### 🟢 TOIT-050 — Message d'erreur clair si l'API est injoignable

**Niveau :** 🟢 débutant

**User Story**
> En tant que **agent d'accueil**, je veux comprendre quoi faire quand le service ne répond pas, afin de ne pas rester bloqué la nuit.

**Critères d'acceptation**
- [ ] Bandeau explicite avec le numéro du 115 et bouton « Réessayer » ; journalisation de l'erreur côté serveur.

**Fichiers concernés :** `src/ToitCommun.Web/Components/`

