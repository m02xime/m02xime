# Maxime Kock-Bouabid

**Développeur full-stack · logiciels métier + IA (MCP, agents)** — Rouen · remote ou hybride

Je conçois des logiciels métier solides, et je leur ajoute une couche IA qui sert vraiment.

*Full-stack developer building business software (ERP, invoicing, cash management) with a useful AI layer: MCP servers, agents, LLM integration. Based in Rouen, France, open to remote.*

## En bref

- **5 ans sur un ERP en production** (facturation, trésorerie, paie, sécurité) : contributeur principal, plus de 2 600 commits et 90 merge requests.
- **IA en production** : conception d'un serveur MCP multi-utilisateurs pour interroger l'ERP depuis Claude (cloisonnement par société, OAuth, journal d'audit).
- **Méthode** : décider par écrit, livrer en petites tranches, tout prouver par des tests. Je développe au quotidien avec des agents (Claude Code, Cursor), encadrés par des règles écrites et une relecture automatique.

## Stack

| | |
| --- | --- |
| Langages | PHP · TypeScript / JavaScript · Python · SQL |
| Back | Laravel · Node.js · Fastify · FastAPI · REST · MySQL · PostgreSQL |
| Front | React · Next.js · Vue 3 · Tailwind CSS · Three.js |
| IA | Serveurs MCP · agents et outils · RAG · API Claude · Ollama |
| Qualité | Vitest · Playwright · PHPUnit · Docker · GitLab CI |

## Projets publics

- **[mcp-lettrage](https://github.com/m02xime/mcp-lettrage)** — Serveur MCP public de lettrage bancaire (rapprocher paiements et factures), en TypeScript sur PostgreSQL, hébergé sur Vercel et inscrit au registre officiel MCP. Une suite d'evals compare un agent sans outil, avec la v1 et avec la v2 des outils : la v2 atteint 100 % de réussite pour un coût 2,6× plus bas par cas.
- **[mcp-evals](https://github.com/m02xime/mcp-evals)** — Outil open source (CLI + paquet npm `@m02xime/mcp-evals`) qui mesure si un serveur MCP améliore vraiment un agent : mêmes cas sans outil et avec un ou plusieurs serveurs, notation en code ou par LLM juge, taux de réussite, coût, latence et variance. Il a montré qu'une v1 d'outil échouait en silence là où la v2 réussit.
- **[laravel-mcp-list-changed](https://github.com/m02xime/laravel-mcp-list-changed)** — Paquet Laravel publié sur [Packagist](https://packagist.org/packages/m02xime/laravel-mcp-list-changed) : les serveurs [laravel/mcp](https://github.com/laravel/mcp) préviennent les clients connectés quand leurs outils changent (notifications MCP `list_changed` sur `subscriptions/listen`). Il est né d'une [PR à laravel/mcp](https://github.com/laravel/mcp/pull/436), que les mainteneurs ont préféré voir publiée en paquet séparé. Opt-in, sans patcher le cœur, testé sur PHP 8.3 à 8.5 et Laravel 12 et 13 (Pest, PHPStan niveau max, CI).
- **[fr-pseudonymizer](https://github.com/m02xime/fr-pseudonymizer)** — Pseudonymisation RGPD de textes français en Python : des règles avec clé de contrôle (NIR, IBAN, carte) et Claude pour les noms, adresses et données de santé, avec un mode hybride qui masque les identifiants avant tout appel au modèle. Des evals reproductibles sur 150 documents synthétiques mesurent les fuites, le coût et la latence : Opus 5.5 masque 100 % des données personnelles, contre 45 % pour les règles seules (uv, mypy strict, FastAPI, CI).
- **[maximekb.fr](https://github.com/m02xime/maximekb.fr)** — Le code de mon portfolio : Next.js 16, un chat sur l'API Claude qui répond à partir de mon CV, 6 démos d'IA jouables, FR/EN, plus de 100 tests. Développé avec des agents encadrés par des règles écrites (CLAUDE.md, relecture automatique, hooks qui lancent les tests).
- **[chesstrain](https://github.com/m02xime/chesstrain)** — Échiquier d'analyse avec Stockfish 19 dans le navigateur, sans serveur ni dépendance : revue de partie avec classement des coups et explications en clair, bibliothèque et statistiques, exercices tirés de mes propres erreurs en répétition espacée.
- **[genea](https://github.com/m02xime/genea)** — Explorateur et éditeur d'arbres généalogiques GEDCOM, entièrement dans le navigateur, avec synchronisation optionnelle (React, TypeScript, Supabase, Vercel).
- **[Partikul](https://github.com/m02xime/Partikul)** — Visualiseur audio-réactif : 30 algorithmes de mouvement, détection de drop, export MP4 vertical (Python, NumPy, Pygame).
- **[DayZic](https://github.com/m02xime/DayZic)** — Playlist YouTube Music renouvelée chaque jour entre découvertes et favoris, automatisée par GitHub Actions (Python, API YouTube Data).

Le site lui-même est en ligne sur **[maximekb.fr](https://maximekb.fr/)**.

## Contact

- **Portfolio** : [maximekb.fr](https://maximekb.fr/)
- **LinkedIn** : [Maxime Kock-Bouabid](https://www.linkedin.com/in/maxime-kock-bouabid/)
- **Email** : [maxkb02@gmail.com](mailto:maxkb02@gmail.com)
