# Prépa entretien .NET

Page web d'entraînement destinée aux candidats Carbon qui préparent un entretien technique .NET.

Elle regroupe les thèmes classiques de ces entretiens sous forme de questions dépliables : le candidat lit la question, formule sa réponse, puis déplie pour comparer avec des pistes de réponse.

> Les réponses proposées sont des repères pour structurer sa réflexion, pas un script à apprendre par cœur. Elles doivent être reformulées et reliées à l'expérience de chaque candidat.

## Contenu

| Section | Thèmes abordés |
|---|---|
| Parcours & environnement | Exemples de questions ouvertes sur l'expérience du candidat (sans réponse) |
| Questions .NET | Logging transverse, `CancellationToken`, place et appel de la validation dans une méthode, middlewares et gestion des exceptions |
| Thread safety & montée en charge | Thread safety d'un repository en mémoire, `lock`, passage à plusieurs instances, éviter les `GetAll`, validations avec SQL Server, évolution du repository |
| Modélisation de la base | Tables et colonnes, relation de location, ID interne vs identifiant public, génération d'identifiants |
| Exercices SQL | Requêtes sans IDE (`JOIN`, `GROUP BY`, `HAVING`, tri), `ORDER BY` en sous-requête, agrégats dans un `WHERE`, index, procédures stockées |
| Message brokers | Cas d'usage Kafka / RabbitMQ, patterns Inbox et Outbox |
| Design patterns | Pattern Strategy pour des sources de données multiples |
| Live coding | Endpoint de location, codes HTTP, thread safety d'une opération en plusieurs étapes |

Les exemples s'appuient sur un domaine fictif : une plateforme de location de films (`Movie`, `Director`, `Customer`, `Rental`).

### Page « Questions ouvertes »

Une seconde page, `questions-ouvertes.html`, regroupe des questions complémentaires. Elle n'est pas liée depuis `index.html` : on la transmet au candidat par son URL (`https://carbon-it.github.io/prepa-entretien-dotnet/questions-ouvertes.html`).

| Section | Thèmes abordés |
|---|---|
| Fondamentaux .NET | Durées de vie de l'injection de dépendances (Singleton, Scoped, Transient), ORM, pattern Unit of Work |
| Qualité, tests et architecture | Mesure et outils de performance, tests unitaires vs tests d'intégration, SonarQube, Clean Architecture |
| Observabilité | Propagation du contexte de trace (`traceparent`) à travers un bus de messages |
| Cas pratique Agile | Animation de l'équipe, suivi de son code jusqu'en production, animateur sans Scrum Master, responsabilité en cas de problème |

Sa progression est enregistrée séparément de celle de `index.html`.

### Page « Async et threads .NET »

Une troisième page, `async-dotnet.html`, est une formation interactive sur l'asynchronisme, les threads et le parallélisme en .NET, destinée aux consultants. Elle a trois niveaux (notions de base, avancées, profondes), avec des simulateurs, des exemples de code et un QCM par niveau. Elle n'est pas liée depuis `index.html` : on la transmet par son URL (`https://carbon-it.github.io/prepa-entretien-dotnet/async-dotnet.html`).

### Page « Prépa RT modernisation legacy »

Une quatrième page, `rt-modernisation.html`, prépare un consultant à un RT client .NET sur une mission de modernisation d'un legacy. Elle n'est pas liée depuis `index.html` : on la transmet par son URL (`https://carbon-it.github.io/prepa-entretien-dotnet/rt-modernisation.html`).

| Section | Thèmes abordés |
|---|---|
| Contexte de la mission | Stack legacy et cible, questions de parcours (sans réponse) |
| Modernisation du legacy | Golden Master et snapshot testing, Strangler Fig avec dual run, sortie des procédures stockées |
| Architecture et DDD | Value Object, tests d'architecture (NetArchTest), pattern Mediator |
| Cache et tests | FusionCache et fail-safe, tests dépendants du temps (`TimeProvider`) ou d'un cache |
| Événementiel, scaling, observabilité | Scaling sur Kubernetes, OpenTelemetry, points clés de Kafka |
| Revue de code : entraînement | Exercice fictif de location de films reprenant les pièges classiques : écarts avec le besoin, bugs, `HttpClient`, `.Result`, gestion des erreurs, tests |
| Améliorations à faire | Ordre de correction en 20 minutes, version corrigée |

Sa progression est enregistrée séparément de celle des autres pages.

### Pages « TimescaleDB et EF Core », « RabbitMQ et .NET », « Cache et Redis .NET »

Trois pages suivent le format de `async-dotnet.html` : trois niveaux (notions de base, avancées, profondes), des simulateurs, des exemples de code C#, une liste de mauvaises pratiques et un QCM par niveau. Chaque sujet est traité sous l'angle .NET. Elles ne sont pas liées depuis `index.html` : on les transmet par leur URL.

| Page | Sujet |
|---|---|
| `timescaledb-dotnet.html` | Hypertables, chunks, `time_bucket`, compression, continuous aggregates, rétention, et leur usage avec EF Core et Npgsql (migrations, mapping, insertion en masse) |
| `rabbitmq-dotnet.html` | Modèle AMQP (exchanges, bindings, queues), `RabbitMQ.Client` 7, ack et prefetch, retry et DLQ, Outbox, MassTransit, quorum queues |
| `cache-redis-dotnet.html` | Cache-aside, `IMemoryCache`, `IDistributedCache`, `HybridCache`, stampede, invalidation, StackExchange.Redis, fonctionnement interne de Redis |

## Fonctionnalités

- Recherche plein texte (insensible aux accents)
- Filtres : questions clés, questions à revoir, questions pas encore vues
- Bouton « Question au hasard » qui privilégie les questions non maîtrisées
- Suivi de progression « Je maîtrise » / « À revoir », enregistré dans le navigateur du candidat (`localStorage`). Rien n'est envoyé à un serveur, et la progression n'est pas partagée entre appareils.

## Structure

```
.
├── index.html               # La page principale : HTML, CSS et JavaScript intégrés
├── questions-ouvertes.html  # Questions complémentaires, non liée depuis index.html
├── async-dotnet.html        # Formation async et threads .NET, non liée depuis index.html
├── rt-modernisation.html     # Prépa RT client modernisation, non liée depuis index.html
├── timescaledb-dotnet.html   # Formation TimescaleDB et EF Core, non liée depuis index.html
├── rabbitmq-dotnet.html      # Formation RabbitMQ et .NET, non liée depuis index.html
├── cache-redis-dotnet.html   # Formation cache et Redis .NET, non liée depuis index.html
└── README.md
```

Chaque page est autonome : aucune dépendance à installer, aucun build. Seule la police Carlito est chargée depuis Google Fonts.

Les quatre pages suivent le Carbon Design System v1.0 : un bloc `<style id="carbon-ds">` copié du design system, puis un bloc `<style id="page">` pour les composants propres à la page, qui n'utilise que les tokens du design system. Un sélecteur Auto / Clair / Sombre dans la barre du haut règle le thème.

## Consulter la page en local

Ouvrir `index.html` dans un navigateur.

## Mise en ligne (GitHub Pages)

1. Dans le dépôt : **Settings → Pages**
2. Source : **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**
3. La page est publiée après une ou deux minutes à l'adresse indiquée en haut de la page Settings → Pages (`https://carbon-it.github.io/prepa-entretien-dotnet/`)

Chaque push sur `main` met la page à jour automatiquement.

## Modifier le contenu

Tout se trouve dans `index.html` (ou `questions-ouvertes.html` pour la seconde page). Les deux pages partagent la même structure : les consignes ci-dessous s'appliquent aux deux. Un `data-id` doit être unique au sein d'une page.

- **Ajouter une question** : copier un bloc `<details class="q" data-id="…">` existant dans la section voulue et lui donner un `data-id` unique. Ce `data-id` sert de clé pour la progression des candidats : ne pas le modifier sur une question existante, sinon la progression associée est perdue.
- **Marquer une question comme clé** : ajouter l'attribut `data-hot` sur la balise `<details>`.
- **Ajouter une section** : copier un bloc `<section class="block" id="…" data-title="…">`. Le sommaire latéral se génère automatiquement à partir de `data-title`.
- **Charte graphique** : les couleurs sont les tokens du bloc `<style id="carbon-ds">`. Pour mettre à jour le design system, remplacer ce bloc par la nouvelle version ; ne pas y ajouter de styles propres à la page.

## Confidentialité

- Le contenu est volontairement générique : aucune mention de client, et l'exercice illustré est fictif.
- Même si le dépôt est privé, une page GitHub Pages est accessible à toute personne qui en connaît l'URL. Ne rien y ajouter qui ne puisse pas être partagé avec un candidat externe.
- La page contient une balise `noindex, nofollow` pour éviter son indexation par les moteurs de recherche.
