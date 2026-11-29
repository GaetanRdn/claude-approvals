# claude-approvals

Un point de départ pour [Claude Approvals](https://code.claude.com/docs/en/approvals) et
[Code Review](https://code.claude.com/docs/en/code-review-customize) sur un projet Angular, avec ou sans Nx.

Deux fichiers à copier à la racine de ton repo :

- `.claude/approvals.yml` : qui doit approuver quoi, et où Claude a le droit d'approuver.
- `REVIEW.md` : ce que « Important » veut dire chez toi, pour Code Review.

## Les niveaux de risque

| Niveau | Chemins | Qui approuve |
| :- | :- | :- |
| Règles du jeu | `.claude/`, `REVIEW.md`, `CLAUDE.md`, `AGENTS.md`, `.github/`, `CODEOWNERS` | 2 humains, jamais l'auteur. Claude ne valide pas. |
| Sensible | auth, interceptors, guards, routes, `app.config*.ts`, `environments/`, `angular.json`, `package.json`, lockfile, config ESLint / Vite / TS, et sur Nx `project.json` / `nx.json` | 2 humains, jamais l'auteur. Claude commente. |
| Par défaut | tout le reste | 1 humain qui n'est pas l'auteur. |
| Bas risque | `*.spec.ts`, `*.stories.ts`, `docs/` | Claude approuve si sa review passe et si le diff fait 300 lignes ou moins. Sinon 1 humain. |

Un fichier qui matche plusieurs règles prend la plus stricte : une PR qui touche un test et un
interceptor suit la règle de l'interceptor.

Sans Nx, les règles qui visent `project.json`, `nx.json` ou les frontières de modules Nx ne matchent
simplement rien : tu peux les garder ou les retirer.

## Avant de l'activer

1. **Adapte les chemins** à ton workspace. Les motifs couvrent les deux conventions de nommage
   (`auth.guard.ts` et `auth-guard.ts`), mais ton auth peut vivre ailleurs que dans un dossier `auth/`.
2. **Laisse `mode: observe`** le temps de quelques PR. Le check montre ce que la politique aurait
   décidé, sans rien bloquer. C'est ce que recommande la doc.
3. **Pour appliquer**, supprime la ligne `mode: observe`, puis rends le check « Claude Approvals »
   **obligatoire** dans les règles de branche GitHub. Sans ça, il ne bloque rien.
4. **Garde ta CI en check obligatoire à part** : une condition de politique ne lit pas les résultats de CI.

## Les pièges que ce modèle évite

- **Un fichier couvert par aucune règle n'est demandé à personne.** D'où la règle par défaut sur `**`.
- **`seats: 1` peut être rempli par l'auteur seul.** Les sièges excluent donc `pr/authors`.
- **`claude: approves` ne lance aucune review.** L'approbation de Claude n'arrive qu'en `override`,
  sous `claude/code_review = pass`.
- **Seuls `REVIEW.md`, la politique et `CODEOWNERS` sont protégés par défaut.** `CLAUDE.md`,
  `AGENTS.md`, `.github/` et le reste de `.claude/` sont listés explicitement.
- **Auto-merge ou merge queue** : avec une politique qui ne demande aucun humain, une PR peut
  partir sans que personne n'intervienne. Vérifie [Merges without human review](https://code.claude.com/docs/en/approvals-github-rules#merges-without-human-review).

Claude Approvals est en bêta publique (plans Team et Enterprise). Référence complète du fichier :
[Claude Approvals policy file reference](https://code.claude.com/docs/en/approvals-policy).
