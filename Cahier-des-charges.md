# Cahier des charges fonctionnel — Toit Commun

## 1. Contexte

Chaque soir, les équipes de maraude, les travailleurs sociaux et les écoutants du 115 cherchent des places d'hébergement d'urgence pour des personnes à la rue. L'information sur les places libres circule souvent par téléphone, structure par structure, et elle est vite périmée : des personnes sont orientées vers des lieux déjà complets, ou inadaptés (couple avec chien, fauteuil roulant, famille).

Toit Commun donne une vue partagée et en temps réel des places libres, et permet de les réserver pour une durée courte, le temps que la personne arrive.

### Objectifs

- Trouver en moins de 30 secondes une place adaptée à la situation de la personne.
- Permettre aux structures de déclarer leurs places en un clic, même en pleine nuit.
- Éviter les déplacements inutiles : réservation temporaire et fraîcheur de l'information visible.
- Ne stocker **aucune** donnée identifiante sur les personnes hébergées.

## 2. Personas

| Persona | Besoin principal |
|---|---|
| **Mehdi, maraudeur** | Trouver une place depuis son téléphone, dans la rue, la nuit |
| **Sandrine, travailleuse sociale** | Orienter une famille avec deux enfants et un chien |
| **Paul, agent d'accueil de nuit** | Mettre à jour ses places en deux secondes entre deux arrivées |
| **Aïcha, coordinatrice au 115** | Avoir une vue d'ensemble du territoire en temps réel |
| **La préfecture / la collectivité** | Connaître les besoins non pourvus pour adapter l'offre |

## 3. Périmètre

### Inclus dans le MVP

- Annuaire des structures avec public accueilli, animaux, accès PMR, capacité.
- Mise à jour en direct des places libres par chaque structure.
- Recherche multicritère et réservation temporaire avec référence courte.

### Hors MVP (évolutions)

- Application mobile hors ligne, notifications de places libérées, carte.
- Tableau de bord des besoins, interopérabilité avec le SI-SIAO, orientation vers le logement durable.

## 4. Règles métier

| Règle | Description |
|---|---|
| **R-01** | **Aucune donnée identifiante** sur les personnes hébergées : une réservation ne contient qu'un nombre de personnes, une référence et le nom de l'équipe qui réserve. |
| **R-02** | Places disponibles = places libres déclarées − personnes des réservations encore actives. |
| **R-03** | Une réservation expire au bout de `Reservations:DureeMinutes` (120 min par défaut) si l'arrivée n'est pas confirmée ; la place est alors libérée. |
| **R-04** | Compatibilité des publics : une structure « Mixte » accueille tout le monde ; sinon le public doit correspondre (à affiner : TOIT-007). |
| **R-05** | Une information de plus de 6 heures est signalée « à vérifier par téléphone » ; les informations fraîches sont proposées en premier. |
| **R-06** | Une structure ne peut modifier que ses propres places (TOIT-030). |

## 5. Exigences non fonctionnelles

- Recherche en moins d'une seconde ; mise à jour visible par tous en moins de 2 secondes (SignalR).
- Utilisable sur téléphone, de nuit, avec une connexion faible.
- Accessible (RGAA).
- Journaux sans aucune donnée personnelle.

## 6. Glossaire

| Terme | Définition |
|---|---|
| **115** | Numéro d'urgence sociale, gratuit, 24 h/24. |
| **SIAO** | Service intégré d'accueil et d'orientation : coordonne l'hébergement dans chaque département. |
| **CHU** | Centre d'hébergement d'urgence. |
| **Maraude** | Équipe qui va à la rencontre des personnes à la rue. |
| **PMR** | Personne à mobilité réduite. |
| **Mise à l'abri** | Hébergement immédiat, souvent pour une nuit. |
