# Review instructions

Projet Angular (avec ou sans Nx). Ces règles calibrent Code Review. Elles ne
remplacent ni la CI ni la politique `.claude/approvals.yml`.

## Ce que Important veut dire ici

Important = ce qui casse un comportement en prod, ouvre un accès ou
empêche un retour arrière :

- un guard qui renvoie `true`, ou laisse passer, quand sa vérification
  échoue ou lève une erreur (fail open) ;
- un interceptor qui retire, déplace ou journalise un jeton
  d'authentification, ou qui envoie ce jeton vers un domaine tiers ;
- `bypassSecurityTrust*`, `[innerHTML]` alimenté par une donnée
  utilisateur, ou une URL construite par concaténation ;
- un accès à `window`, `document` ou `localStorage` exécuté côté serveur
  (hors `isPlatformBrowser` ou `afterNextRender`) dans une app SSR ;
- dans un `project.json`, `nx.json` ou `angular.json` : budgets
  supprimés ou relevés, optimisation coupée en production, cible de
  build ou de déploiement modifiée ;
- une règle `@nx/enforce-module-boundaries` désactivée, par config ou
  par `eslint-disable`, pour faire passer un import entre scopes.

Le style, le nommage et les suggestions de refacto sont Nit au maximum.

## Plafonner les nits

Au plus cinq Nits par review.

## Ne pas signaler

- Ce que la CI vérifie déjà : lint, formatage, erreurs de type.
- Les fichiers générés : `*.generated.ts`, `dist/`, `.nx/`, `coverage/`.
- `pnpm-lock.yaml`, sauf pour signaler qu'il change sans `package.json`.

## Toujours vérifier

- Un guard, un interceptor ou une route protégée modifiés ont un test
  qui couvre le cas refusé, pas seulement le cas autorisé.
- Un `subscribe()` dans un composant est détruit avec le composant
  (`takeUntilDestroyed`, `toSignal`, ou pipe `async`).
- Une nouvelle route lazy reste derrière le même guard que ses voisines.
- Une nouvelle variable d'environnement ne contient pas de secret
  livré au navigateur.

## Exiger une preuve

Une affirmation sur un comportement cite le fichier et la ligne
(`fichier:ligne`) qui le prouvent. Pas de déduction depuis un nom de
fonction.
