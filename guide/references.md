# Références officielles

## Claude web

- [Créer et gérer des Projets](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)
- [Activer et utiliser la recherche web](https://support.claude.com/en/articles/10684626-enable-and-use-web-search)
- [RAG dans les Projets](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects)
- [Mémoire et recherche dans les conversations](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)
- [Artefacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them)
- [Connecteurs MCP](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp)
- [Cowork sur le web, ordinateur et mobile](https://support.claude.com/en/articles/15520349-use-claude-cowork-on-web-desktop-and-mobile)

## Claude Code

- [Commandes, mode plan et arrière-plan](https://code.claude.com/docs/en/cli-reference)
- [Sélecteur de modèles et réglages](https://code.claude.com/docs/en/model-config)
- [Commandes interactives et contexte](https://code.claude.com/docs/en/interactive-mode)
- [Permissions](https://code.claude.com/docs/en/permissions)
- [CLAUDE.md et mémoire](https://code.claude.com/docs/en/memory)
- [Skills](https://code.claude.com/docs/en/skills)
- [MCP](https://code.claude.com/docs/en/mcp)
- [Agents personnalisés](https://code.claude.com/docs/en/sub-agents)

## Nouveautés depuis le tournage (décembre 2026)

La vidéo reste valable : les commandes montrées (`/model`, `/context`, `/compact`, `/memory`, `/mcp`, mode plan, skill et agent) n'ont pas changé. Voici ce qui s'est ajouté depuis.

- **Modèles** : Claude Fable 5.2 (9 novembre) est le Fable par défaut, Haiku 5.5 (7 octobre) le Haiku par défaut. Opus 5.5 et Sonnet 5.5 restent en place. Sonnet 4.5 est retiré de l'API depuis le 30 novembre. [Vue d'ensemble des modèles](https://platform.claude.com/docs/en/about-claude/models/overview)
- **Revue de code** : `/code-review` suit le fichier `REVIEW.md` du dépôt et classe ses remarques en Important, Pre-existing ou Nit. Dans l'exemple Kotlin, un `REVIEW.md` peut exiger un test pour chaque seuil.
- **Plugins** : `/plugin install owner/repo` installe un plugin directement depuis GitHub, sans redémarrer. Un skill long peut continuer en arrière-plan. [Plugins](https://code.claude.com/docs/en/plugins)
- **Code Mode** (expérimental) : Claude écrit un script qui enchaîne ses appels d'outils et ne renvoie que le résultat utile. [Code Mode](https://code.claude.com/docs/en/code-mode)
- **Hooks** : nouvel événement `Interrupt`, et `"onFailure": "block"` pour qu'un hook en échec bloque l'action. [Hooks](https://code.claude.com/docs/en/hooks)
- **MCP** : un serveur peut demander une précision pendant un appel (élicitation, disponible pour tous) et lancer une tâche longue en arrière-plan.
- **Claude web** : Plugins, Skills et connecteurs sont réunis sur une seule page Plugins ; un artifact peut s'installer comme application Mac ou Windows.

Le détail est dans le [journal de Claude Code](https://code.claude.com/docs/en/changelog) et le [journal de Claude](https://claude.com/changelog).

## Exemples de sources et de code

- [SNCF Voyageurs | Bagages à bord des TGV INOUI](https://www.sncf-voyageurs.com/fr/voyagez-avec-nous/en-france/tgv-inoui/vos-bagages-et-consignes/)
- [Terraform Change Review](https://github.com/riadh-mnasri/terraform-change-review)
- [Rapport de démonstration](https://github.com/riadh-mnasri/terraform-change-review/blob/main/docs/example-review.md)
