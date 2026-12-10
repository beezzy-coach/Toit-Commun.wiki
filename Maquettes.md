# Maquettes (wireframes) — Toit Commun

Maquettes texte de départ. Les maquettes graphiques sont à réaliser par l'équipe (ticket TOIT-035) et à ajouter ici.

## 1. Trouver une place — `/recherche`

```
┌──────────────────────────────────────────────────────────────────┐
│ 🏠 Toit Commun          Trouver une place   Mettre à jour mes places │
├──────────────────────────────────────────────────────────────────┤
│ Public [Famille ▼]  Personnes [3]  ☑ Avec un animal  ☐ PMR       │
│ [📍 Utiliser ma position] (TOIT-010)            [ Rechercher ]   │
│ ┌──────────────────────────────────────────────┬─────────────┐  │
│ │ Le Phare                                     │     2       │  │
│ │ 88 cours Émile-Zola, Villeurbanne · à 1,8 km │  place(s)   │  │
│ │ 🐕 Animaux acceptés  ♿ Accès PMR             │ [Appeler]   │  │
│ │                                              │ [Réserver]  │  │
│ └──────────────────────────────────────────────┴─────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

## 2. Mettre à jour mes places — `/structures`

Une ligne par structure : nom, public, compteur `[−] 3 / 40 [+]`, heure de mise à jour. Cible TOIT-031 : l'agent ne voit que SA structure, avec un très gros compteur.

## 3. Réservation confirmée (TOIT-008)

```
✅ Place réservée jusqu'à 23 h 40
   Référence à donner à l'accueil :   TC-4F7K
   Le Phare — 88 cours Émile-Zola, Villeurbanne   [Itinéraire] [Partager]
```

## 4. Application mobile (TOIT-013)

Écran unique de recherche (mêmes critères), liste des résultats, détail avec « Appeler », « Itinéraire », « Réserver ».
