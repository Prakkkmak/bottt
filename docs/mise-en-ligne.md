# Mettre le site en ligne

Première installation sur Vercel et Supabase hébergé. Pour travailler en local, voir le [README](../README.md#démarrer-en-local).

## Étapes

1. Créer un dépôt avec ce dossier, sans `.env*`, `.docker/`, `node_modules/` ou `.next/`, puis l’importer dans Vercel (projet Next.js).
2. Appliquer les fichiers `supabase/migrations/` au projet Supabase distant avec le workflow GitHub décrit ci-dessous. Le premier lancement applique toutes les migrations ; les suivants appliquent seulement celles qui manquent. Les exemples locaux ne sont pas importés.
3. Renseigner les variables de `.env.example` dans Vercel. La clé de service reste côté serveur ; seule la clé publique peut avoir le préfixe `NEXT_PUBLIC_`.
4. Configurer le fournisseur d’e-mails d’Auth, utiliser `supabase/templates/code.html` pour la confirmation et la connexion, choisir un code à 6 chiffres avec une expiration de 600 secondes. Vérifier l’URL réelle du site et les limites d’envoi.
5. Activer la protection Turnstile dans Supabase Auth avec sa clé secrète, et renseigner `NEXT_PUBLIC_TURNSTILE_SITE_KEY` dans Vercel. Sans clé publique configurée, le formulaire bloque les inscriptions sur Vercel. Tester aussi le rejet des requêtes directes sans jeton par Supabase.
6. Créer le compte du propriétaire, puis lui donner le rôle `organizer` depuis un accès administrateur à la base. Le site ne permet pas à un utilisateur de s’attribuer ce rôle. Un organisateur peut ensuite en nommer d’autres depuis « Organiser » ; retirer ce rang demande toujours l’accès administrateur.
7. Configurer Resend, `MAIL_FROM`, `NEXT_PUBLIC_SITE_URL` et `SUPABASE_SERVICE_ROLE_KEY` (clé secrète du projet, sans préfixe `NEXT_PUBLIC_`) : sans cette clé, les e-mails d’inscription et de liste d’attente ne partent pas. Une annonce à tout le cercle envoie un e-mail par compte : vérifier que l’offre Resend couvre ce volume en plus des autres e-mails du jour (l’offre gratuite s’arrête à 100 par jour, et les e-mails suivants, liste d’attente comprise, échouent jusqu’au lendemain). Pour des rappels à l’heure même sans visite du site et pour les nouvelles tentatives, ajouter `CRON_SECRET` et un ordonnanceur authentifié vers `/api/cron` au moins toutes les 5 minutes. Le rythme disponible dépend de l’offre d’hébergement ; aucun abonnement ni ordonnanceur distant n’est créé par ce projet.
8. Refaire les tests de connexion, de droits et d’envoi sur le déploiement réel. L’ajout d’une double authentification des organisateurs et des sauvegardes est à prévoir avant l’ouverture publique.

## Référencement

Le site s’appuie sur `NEXT_PUBLIC_SITE_URL` (ou, à défaut, le domaine de production Vercel) pour ses liens canoniques, son plan du site et ses données structurées. Après la mise en ligne :

1. Ouvrir [Google Search Console](https://search.google.com/search-console), ajouter la propriété du domaine et choisir la validation par balise HTML. Copier la valeur `content` de la balise dans la variable `GOOGLE_SITE_VERIFICATION` de Vercel (production), redéployer, puis valider.
2. Dans Search Console, envoyer `https://<domaine>/sitemap.xml` et demander l’indexation de la page d’accueil et de `/blood-on-the-clocktower`.
3. Faire de même dans [Bing Webmaster Tools](https://www.bing.com/webmasters), qui peut importer la propriété depuis Search Console.
4. Facultatif : une fiche Google Business Profile, sans adresse publique (zone desservie : Brest), rend le groupe visible sur Google Maps. Le lien du site partagé sur les groupes et pages du jeu (Discord, Facebook, ludothèques et bars à jeux brestois) aide aussi les moteurs à le trouver.

Le [test des résultats enrichis](https://search.google.com/test/rich-results) vérifie les données structurées de la page d’accueil quand une partie publique est prévue.

## Activer les migrations automatiques

Supabase conserve l’historique des migrations appliquées, mais la connexion Vercel–GitHub ne lui envoie pas les fichiers SQL. Le workflow `.github/workflows/supabase-production.yml` s’en charge. Il utilise le CLI Supabase, peut être lancé à la demande et démarre automatiquement lorsqu’un changement dans `supabase/migrations/` est poussé sur `main`.

1. Ouvrir les [jetons d’accès Supabase](https://supabase.com/dashboard/account/tokens), puis créer un jeton nommé `GitHub Blood on the Tanguy Tower`, limité au projet de production. Accorder **Read** à **Project Settings**, **API Keys**, **API Key Secrets** et **Connection Pooling**. Cette dernière permission se trouve dans **Database** et permet de récupérer la connexion IPv4 nécessaire depuis GitHub Actions ; sans elle, `supabase link` peut réussir alors que `supabase db push` échoue avec une erreur IPv6. Voir les [permissions Supabase](https://supabase.com/docs/guides/platform/personal-access-tokens#permission-scopes) et la [connexion IPv4 en mode session](https://supabase.com/docs/guides/database/connecting-to-postgres#shared-pooler-session-mode). Copier le jeton pour l’étape suivante.
2. Dans le dépôt GitHub : **Settings → Environments → Production → Environment secrets → Add secret**. Créer l’environnement `Production` s’il n’existe pas encore. Le workflow utilise cet environnement pour accéder aux secrets. Ajouter chacun de ces trois secrets :

   | Nom | Valeur |
   | --- | --- |
   | `SUPABASE_ACCESS_TOKEN` | Le jeton personnel créé à l’étape 1, différent de la clé publique de l’application. |
   | `SUPABASE_DB_PASSWORD` | Le mot de passe de la base choisi à la création du projet Supabase. En cas d’oubli, le réinitialiser dans **Supabase → Database → Settings**. |
   | `SUPABASE_PROJECT_ID` | La référence du projet, visible dans **Supabase → Project Settings → General** ou dans l’URL du tableau de bord, sans `https://` ni `.supabase.co`. |

3. Dans GitHub : **Actions → Supabase — migrations de production → Run workflow**, choisir `main` et confirmer **Run workflow**. Attendre que l’exécution soit verte. L’étape finale affiche l’historique local et distant des migrations.
4. Dans Supabase : ouvrir **Table Editor**. Les tables `profiles`, `sessions`, `session_addresses`, `venues`, `session_series`, `bookings`, `invitations`, `notifications`, `notification_kinds`, `notification_choices`, `announcements`, `invitation_optouts`, `scripts`, `series_registrations` et `action_limits` doivent être présentes. Le site doit afficher une liste vide de parties plutôt que l’erreur d’indisponibilité.

Ces secrets restent dans GitHub Actions ; les fichiers publics contiennent uniquement leurs noms. Le workflow n’applique ni `seed.sql`, ni les réglages d’Auth de `config.toml`, ni les secrets Vault. Il ne réactive donc pas les inscriptions. Les réglages de CAPTCHA et de courrier se configurent séparément dans Supabase et Vercel.

Pour les futurs changements de schéma, ajouter une **nouvelle** migration plutôt que modifier un fichier déjà appliqué. Garder les migrations compatibles avec le site déployé : le traitement GitHub et le déploiement Vercel démarrent indépendamment. Une exécution en échec arrête les migrations suivantes ; elle ne relance pas celles déjà enregistrées avec succès. Une nouvelle exécution permet de reprendre après correction.

Documentation de référence : [Supabase Auth](https://supabase.com/docs/guides/auth/auth-email-passwordless), [installation locale](https://supabase.com/docs/guides/local-development/cli/getting-started), [Supabase avec Docker](https://supabase.com/docs/guides/self-hosting/docker), [Next.js](https://nextjs.org/docs/app/getting-started/installation).
