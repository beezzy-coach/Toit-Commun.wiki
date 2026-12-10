# Environnement .NET

⚠️ **À lire en premier si vous découvrez le projet.**

## 1. Installer

- **SDK .NET 8** : https://dotnet.microsoft.com/download (vérifiez avec `dotnet --version`).
- **Un IDE** : Visual Studio 2022 (Windows), JetBrains Rider (tous systèmes) ou VS Code + extension C# Dev Kit.
- **Docker Desktop** pour SQL Server.
- Pour l'application mobile (TOIT-013) : `dotnet workload install maui`, et Android Studio / Xcode selon la cible.

## 2. Lancer en développement

1. `docker compose up sqlserver` (la première fois, l'image fait environ 1,5 Go).
2. Ouvrez `ToitCommun.sln`, configurez un démarrage multiple `ToitCommun.Api` + `ToitCommun.Web`, puis F5.
3. Swagger s'ouvre sur http://localhost:5000/swagger, le back-office sur http://localhost:5080.

## 3. Se connecter à la base

Serveur `localhost,1433`, utilisateur `sa`, mot de passe de `.env`, option « Trust server certificate ». Outils : Azure Data Studio, SSMS, l'onglet Database de Rider.

## 4. Bonnes pratiques du projet

- Les règles métier vont dans `ToitCommun.Domain`, sans dépendance à ASP.NET ni à EF Core : elles se testent en millisecondes.
- Async partout pour les accès à la base (`ToListAsync`, `SaveChangesAsync`).
- `DateTimeOffset.UtcNow` côté serveur ; conversion en heure de Paris à l'affichage seulement.
- Jamais de donnée identifiante sur une personne hébergée, ni dans la base, ni dans les journaux (règle R-01).
