# Blood on the Tanguy Tower

Le site du groupe brestois de Blood on the Clocktower (BOTTT) : les organisateurs y annoncent les parties, les joueurs s’y inscrivent en choisissant leur place autour de la Tour Tanguy. Il est construit avec Next.js, Supabase Auth et PostgreSQL, tourne en production sur Vercel et Supabase hébergé, et en local avec Docker Compose et Mailpit.

## Démarrer en local

Prérequis : Docker Desktop lancé, Node.js 22 ou plus et pnpm. Sous Windows, `DEMARRER.ps1` prépare et lance tout, worker compris ; Ctrl+C arrête le site et le worker, et les conteneurs restent lancés. Sinon, depuis ce dossier :

```sh
pnpm install
pnpm local:setup     # identifiants locaux dans .docker/, .env.docker et .env.local
pnpm local:up
pnpm local:migrate
pnpm local:seed
pnpm dev
```

Dans un second terminal, `pnpm local:worker` traite la file chaque minute : nouvelles dates des séries, rappels et e-mails en attente. Sans lui, les inscriptions fonctionnent mais ces envois attendent. `pnpm local:stop` arrête les conteneurs sans effacer les données, gardées dans le volume Docker `le-cercle-local_cercle-db`. `pnpm local:setup` ne remplace jamais un `.env.local` qui pointe vers un projet Supabase distant.

| Service | Adresse |
| --- | --- |
| Site | http://127.0.0.1:3000 |
| Boîte mail locale (Mailpit) | http://127.0.0.1:54324 |
| Supabase Studio | http://127.0.0.1:55433 |
| API Supabase | http://127.0.0.1:54321 |
| PostgreSQL | 127.0.0.1:55432 |

Pour vous connecter, saisissez `camille@cercle.test` (organisateur d’exemple) ou une nouvelle adresse comme `nouveau@cercle.test`, puis lisez le code dans la boîte mail locale. Les lieux, parties et joueurs d’exemple sont fictifs ; n’utilisez que des comptes fictifs. Tout n’écoute que sur 127.0.0.1, et Mailpit comme Studio sont sans authentification : ne publiez pas cette pile sur Internet.

## Fonctionnalités

- Connexion par code reçu par e-mail, sans mot de passe ; le pseudo est demandé à la première connexion.
- Parties publiques ou réservées aux membres, ponctuelles ou récurrentes, avec un script facultatif et un lieu habituel ou ponctuel dont l’adresse reste privée.
- Inscription en choisissant sa place, invités sans compte, inscription à chaque date d’une série, liste d’attente qui place automatiquement la personne suivante.
- Rangs voyageur·se, membre et organisateur·rice, parrainage par lien à usage unique.
- E-mails de confirmation, de liste d’attente, de rappel et de changement, messages des organisateurs aux inscrits et annonces au cercle ; chacun choisit dans son profil les e-mails facultatifs qu’il reçoit.
- Pages « Apprendre » : règles, scripts du cercle et fiches de tous les rôles, en français ou en anglais.
- Ajout à l’agenda, liens de carte, groupes Facebook, Signal et Discord, pages légales et référencement.

Les règles en détail (places, liste d’attente, notifications, limites d’envoi, données conservées) sont dans [docs/fonctionnement.md](docs/fonctionnement.md).

## Protection des données

Les droits sont vérifiés côté serveur et dans PostgreSQL (RLS), et les fonctions identifient toujours l’appelant par sa session. L’adresse précise d’une partie n’est lisible que par les organisateurs, les inscrits confirmés et les personnes dont un·e invité·e est confirmé·e (à partir de 48 h avant la partie pour les voyageur·ses) ; les e-mails des joueurs ne sont jamais montrés aux autres. Chaque page envoie une politique de sécurité du contenu (CSP) avec un nonce, posée par `proxy.ts`.

Seule une session ouverte avec un code reçu par e-mail donne accès à un compte. Cette protection suppose que, dans Supabase Auth, « Confirm email » et « Secure email change » restent activés, et que la liaison manuelle d’identités, les passkeys, le fournisseur téléphone et les hooks de jeton d’accès restent désactivés. Le détail est dans [docs/fonctionnement.md](docs/fonctionnement.md#protection-des-données).

## Vérifications

```sh
pnpm typecheck
pnpm test
pnpm build
node node_modules/tsx/dist/cli.mjs --env-file=.env.local tests/local-integration.ts   # pile locale lancée
```

Ce que couvrent les tests : [docs/fonctionnement.md](docs/fonctionnement.md#tests).

## Mise en ligne

Le site se déploie sur Vercel. Le workflow `.github/workflows/supabase-production.yml` applique à Supabase les nouvelles migrations à chaque push sur `main` qui modifie `supabase/migrations/`, une fois ses secrets configurés. La première installation (variables, Auth, Turnstile, Resend, premier organisateur, secrets du workflow, référencement) est décrite pas à pas dans [docs/mise-en-ligne.md](docs/mise-en-ligne.md).

## Contribuer, sécurité et licence

Les contributions sont les bienvenues : [CONTRIBUTING.md](CONTRIBUTING.md) explique comment travailler en local et les règles à respecter, en particulier pour les migrations. Une faille de sécurité se signale en privé, comme l’explique [SECURITY.md](SECURITY.md), jamais dans une issue publique.

Le contenu de ce dépôt (code, textes, logo de la Tour Tanguy) est publié sous la [licence MIT](LICENSE). Les polices de `public/fonts/` gardent leur propre licence, la SIL Open Font License, jointe à côté de chaque famille. Les logos Facebook, Signal et Discord de l’en-tête (`public/community.svg`) viennent de [Simple Icons](https://simpleicons.org) (CC0) ; ces marques appartiennent à leurs propriétaires.

Blood on the Clocktower est un jeu créé par Steven Medway et édité par The Pandemonium Institute ; le jeu, son nom et ses contenus appartiennent à leurs ayants droit. BOTTT est un projet communautaire gratuit et indépendant, ni affilié à The Pandemonium Institute ni approuvé par lui. La licence MIT ne couvre pas le jeu. Elle ne couvre pas non plus les textes des rôles et des règles (`data/characters.json`, feuille de règles) ni les icônes et logos de `public/roles/`, qui appartiennent à The Pandemonium Institute ; les traductions françaises sont celles de BambiPotato, sous licence CC BY 4.0.
