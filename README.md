# claude-approvals

Un point de départ pour [Claude Approvals](https://code.claude.com/docs/en/approvals) et
[Code Review](https://code.claude.com/docs/en/code-review-customize) sur un projet Angular, avec ou sans Nx.

Deux fichiers à copier à la racine de ton repo :

- `.claude/approvals.yml` : qui doit approuver quoi, et où Claude a le droit d'approuver.
- `REVIEW.md` : ce que « Important » veut dire chez toi, pour Code Review.

> Construit à partir de la doc officielle de Claude Approvals, pas encore éprouvé sur un repo en
> production. Si Approvals refuse le fichier chez toi, ou si une règle ne fait pas ce qu'elle annonce,
> [ouvre une issue](https://github.com/GaetanRdn/claude-approvals/issues).

**Combien vous êtes ?** La politique principale demande deux relecteurs qui ne sont pas l'auteur sur
les chemins sensibles : il faut au moins 3 personnes avec droit d'écriture, sinon ces PR restent
bloquées. À deux, prends `variantes/petite-equipe/.claude/approvals.yml` : un relecteur non auteur
partout, et la review de Claude sur chaque PR.

## Les niveaux de risque

| Niveau | Chemins | Qui approuve |
| :- | :- | :- |
| Règles du jeu | `.claude/`, `REVIEW.md`, `CLAUDE.md`, `AGENTS.md`, `.github/`, `CODEOWNERS` | 2 humains, jamais l'auteur. Claude ne valide pas. |
| Sensible | auth, interceptors, guards, routes, `app.config*.ts`, `environments/`, `angular.json`, `package.json`, lockfile, config ESLint / Vite / TS, et sur Nx `project.json` / `nx.json` | 2 humains, jamais l'auteur. Claude commente. |
| Par défaut | tout le reste | 1 humain qui n'est pas l'auteur. |
| Bas risque | `*.spec.ts`, `*.stories.ts`, `docs/` | Claude approuve si sa review passe et si le diff fait 300 lignes ou moins. Sinon 1 humain. |

Les montées de version ouvertes par Dependabot ou Renovate ne demandent qu'un relecteur sur les
fichiers de dépendances. Si un humain pousse un commit sur la PR, la condition tombe et la règle
redemande deux personnes.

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

## Passer de l'observation à l'application

En observation, chaque PR reçoit un check dont le titre commence par **(observe mode)** : c'est ce
que la politique aurait décidé. Laisse tourner le temps d'avoir des PR de chaque niveau, puis passe
en revue :

1. **Ce qui serait parti sans autre humain que l'auteur.** Ouvre chaque PR que la politique aurait
   laissée passer avec l'auteur seul. Toutes doivent être du bas risque. Une seule PR de template,
   de composant ou de service dans le lot, et tes chemins sont mal découpés.
2. **Ce qui aurait attendu deux relecteurs.** Si ça arrive tous les jours, ton niveau « Sensible »
   est trop large, et l'équipe finira par contourner la règle. Resserre les chemins plutôt que de
   baisser le nombre de relecteurs.
3. **Les fichiers que rien ne couvre.** Un titre qui commence par **No rule applies to**, ou un
   check neutre, veut dire qu'un fichier a échappé à la politique. Corrige les chemins.
4. **L'écart avec tes relecteurs.** La doc le dit : on applique quand les titres du check
   correspondent à ce que tes relecteurs ont réellement décidé. Une PR où un humain a demandé des
   changements alors que la politique l'aurait approuvée, c'est une règle à revoir.
5. **Le coût.** L'observation est facturée (reviews et classifiers). Regarde la consommation avant
   d'appliquer.

Ensuite, dans cet ordre : supprime `mode: observe`, rends le check « Claude Approvals » obligatoire,
garde ta CI obligatoire à part, et relance l'évaluation des PR ouvertes avec `@claude approvals rerun`.
Le détail est dans [Set up Claude Approvals](https://code.claude.com/docs/en/approvals-setup).

## Vérifier que le fichier est accepté

Ouvre une PR qui ajoute `.claude/approvals.yml`. Claude commente qu'il a trouvé le fichier valide,
ou un check **This change breaks a policy file** liste ce qui est refusé. Merge seulement après ce
commentaire.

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
