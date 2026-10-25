| English| Français |
| --- | --- |
| [VoilaVoila CMS commands and reference](#VoilaVoila-CMS-commands-and-reference) | [Commandes et références de VoilaVoila CMS](#Commandes-et-références-de-VoilaVoila-CMS) |

# VoilaVoila CMS commands and reference

Reference for **VoilaVoila CMS 1.1.0**, optional **WordPress Porter 1.0.0**, and the GitHub preparation kit. Checked against the supplied source files on 25 October 2026.

Terminal examples use macOS/Linux and start at the CMS root, containing `index.php`, `admin.php` and `bin/`. Replace example paths and identifiers with your own values.

## Contents

1. [Native commands](#native-commands)
2. [PHP and requirements](#php-and-requirements)
3. [Storage and environment](#storage-and-environment)
4. [Local development server](#local-development-server)
5. [Installation and recovery](#installation-and-recovery)
6. [SQLite migration](#sqlite-migration)
7. [Logs](#logs)
8. [SQLite diagnostics](#sqlite-diagnostics)
9. [Docker](#docker)
10. [URLs and keyboard shortcuts](#urls-and-keyboard-shortcuts)
11. [WordPress Porter](#wordpress-porter)
12. [Development](#development)
13. [Administration actions](#administration-actions)
14. [Publish this wiki page](#publish-this-wiki-page)

## Native commands

The application console is `bin/console.php`. Its operational messages are currently French in CMS 1.1.0.

| Command | Purpose | Effect to understand |
| --- | --- | --- |
| `php bin/console.php` | Show help | Same help with `php bin/console.php help`. |
| `php bin/console.php status` | Show CMS/PHP versions, SQLite path, installation status, content/media counts and PHP extensions | Storage initialization happens before the summary. |
| `php bin/console.php install-key` | Print the first-installation key | Available only before owner installation. |
| `php bin/console.php migrate` | Initialize or migrate storage with the 1.1 engine | Use after a complete backup and engine replacement. |
| `php bin/console.php reset-owner` | Change the existing owner's password from the server | Revokes sessions, replaces the recovery code and clears access rate-limit records. |
| `php bin/console.php safe-mode` | Restore a troubleshooting configuration | Persistently disables all plugins and selects Profil Or. |

**Every command in this console loads the engine.** On empty storage, even help or `status` can create SQLite, technical directories and an installation key. If a 1.0 state exists, initialization can migrate it. Check the working directory and `VV_STORAGE_PATH` first.

The printed 1.1.0 help omits `migrate`, although that command is implemented. There is no native console command for editorial export/restore, creating pages, individually activating plugins or adding another user.

## PHP and requirements

These inspect PHP without starting the CMS:

```sh
php -v
php -m
php --ini
command -v php
```

| Requirement | Use |
| --- | --- |
| PHP 8.3+ | CMS runtime; deploy a maintained branch with current patches. |
| DOM, mbstring, fileinfo, pdo_sqlite | Required by the 1.1 engine. |
| GD with the relevant codecs | Validate JPG/JPEG, PNG and WebP uploads. |
| ZIP | Module and backup archives. |
| Tokenizer | WordPress Porter PHP analysis. |
| `sqlite3` executable | Optional terminal diagnostics, distinct from the `pdo_sqlite` extension. |
| Python and Node | Optional GitHub-kit development checks. |

CLI PHP can have different configuration from Apache/PHP-FPM. `php --ini` describes the terminal runtime. If `status` stops before its summary, use `php -m` and `php --ini`: bootstrap refuses missing mandatory extensions. Without hosting SSH/CLI, use administration screens and SFTP.

## Storage and environment

The default data directory is `storage/` under the CMS root.

| Variable | Meaning |
| --- | --- |
| `VV_STORAGE_PATH` | Absolute private storage path; website and CLI must use the same one. |
| `VV_TRUSTED_PROXIES` | Exact proxy IP addresses allowed to supply HTTPS protocol information, comma separated; not CIDR ranges. |

Example using existing storage outside the web root for one command:

```sh
VV_STORAGE_PATH='/private/path/voilavoila' php bin/console.php status
```

To keep that path for the current terminal session:

```sh
export VV_STORAGE_PATH='/private/path/voilavoila'
php bin/console.php status
```

When moving an installation, move **all** storage before changing this setting. A wrong path can initialize fresh storage. Configure trusted proxies only for a real proxy whose forwarded headers you control; this variable does not provide HTTPS.

The `storage/...` paths below assume default storage. Adapt them when using `VV_STORAGE_PATH`.

## Local development server

From the CMS directory:

```sh
php -d memory_limit=256M -d upload_max_filesize=64M -d post_max_size=70M -S 127.0.0.1:8787 router.php
```

Open `http://127.0.0.1:8787/install.php` for a new installation or `http://127.0.0.1:8787/admin.php` for an existing one. Keep the terminal open; **Ctrl+C** stops this server.

The PHP built-in server is for local testing. Public deployment requires PHP hosting, HTTPS and appropriate Apache/Nginx storage protection.

Optional macOS launcher, with PHP already installed:

```sh
chmod u+x Lancer-Mac.command
./Lancer-Mac.command
```

It checks status, attempts to print the first-install key, opens the browser and starts the local server. The French “Le CMS est déjà installé” message is expected when an owner exists. macOS double-click execution was not validated in the preparation environment.

## Installation and recovery

### First installation

```sh
php bin/console.php install-key
```

Enter the key in `install.php`, create the owner and keep the displayed recovery code offline. Without terminal access, open the installer and retrieve `storage/setup-key.php` over SFTP: the key follows the first PHP protection line.

Successful installation removes the key and locks the installer. `install-key` then returns an error as expected.

### Forgotten password with server access

```sh
php bin/console.php reset-owner
```

Enter a new password at the prompt: **14–72 bytes**. This changes the existing owner access and prints a new recovery code to store offline. Interactive masked input uses `stty`; prefer a POSIX/SSH terminal.

Without server access, use the offline code at `login.php?mode=recovery`. It is one-use and replaced after recovery. There is no automatic password-reset email.

### Broken theme or plugin

Skip plugins for one authenticated admin request:

```text
admin.php?view=plugins&safe=1
```

Change the persistent configuration:

```sh
php bin/console.php safe-mode
```

Content remains available. Re-enable desired plugins and choose a theme through administration. WordPress Porter downloads/analysis are unavailable while that plugin is disabled.

## SQLite migration

The following command belongs to the **1.1 engine**, after its files have been copied:

```sh
php bin/console.php migrate
php bin/console.php status
```

Recommended order: editorial export, complete private engine/storage backup, maintenance, close editors, enable `pdo_sqlite`, replace engine files while retaining storage/custom modules, then migrate with the correct `VV_STORAGE_PATH`.

Initialization of the 1.1 engine can also perform migration automatically. Owner access, content/revisions, settings and media links are retained. An image already rebuilt as PNG by 1.0 stays PNG.

For rollback, restore the matching 1.0 engine and its complete pre-migration storage copy together. Replacing code alone does not transfer new SQLite edits into old JSON.

## Logs

| File | Contents |
| --- | --- |
| `storage/logs/access.txt` | CMS PHP requests: UTC time, method, query-free path, status, direct IP and duration. |
| `storage/logs/error.txt` | Captured PHP/application errors. |
| `access.1.txt` through `access.3.txt` | Access log archives. |
| `error.1.txt` through `error.3.txt` | Error log archives. |

Read recent lines or follow new records:

```sh
tail -n 100 storage/logs/error.txt
tail -n 100 storage/logs/access.txt
tail -F storage/logs/error.txt
```

**Ctrl+C** stops following. Logs rotate separately at 5 MiB, retaining the current file and three archives. Static assets and requests blocked before PHP belong to hosting logs. CLI calls do not become HTTP access records in `access.txt`.

Without SSH, use **Security → Separate text logs** to download each log. Share only redacted excerpts; raw logs and access codes must not be posted in the wiki.

## SQLite diagnostics

These use the optional `sqlite3` executable in **read-only mode**. PDO SQLite can run the CMS even when this terminal program is absent.

```sh
sqlite3 -version
sqlite3 -readonly storage/cms.sqlite ".tables"
sqlite3 -readonly storage/cms.sqlite ".schema contents"
sqlite3 -readonly storage/cms.sqlite "PRAGMA integrity_check;"
sqlite3 -readonly storage/cms.sqlite "PRAGMA foreign_key_check;"
sqlite3 -readonly storage/cms.sqlite "SELECT type, status, COUNT(*) AS total FROM contents GROUP BY type, status;"
```

`integrity_check` returns `ok` when its checks find no anomaly. `foreign_key_check` returns no rows when it finds no foreign-key violation. These checks do not replace a complete backup.

| Table | Role |
| --- | --- |
| `contents` | Pages/posts, with types `page` and `post`. |
| `revisions` | Prior content versions. |
| `cms_state` | Owner, settings, media metadata and other application state. |

Use administration for changes: direct SQL writes bypass application validation, revisions and protections.

## Docker

From the folder containing `compose.yaml`, with Docker and Compose installed:

```sh
docker compose up -d --build
docker compose ps
docker compose exec cms php bin/console.php status
docker compose exec cms php bin/console.php install-key
docker compose logs --tail=100 cms
docker compose stop
docker compose start
```

The service is `cms`, with local URL `http://127.0.0.1:8787`. `install-key` applies to first installation. `stop` retains the named storage/module volumes. Recovery commands can run in the container by replacing the final argument of `docker compose exec cms php bin/console.php ...` with the required command.

Docker scaffolding was supplied but not executed in the validation environment. Check GD JPEG/WebP codecs, HTTPS and volumes on the real deployment. Docker logs and `access.txt`/`error.txt` files are distinct sources.

## URLs and keyboard shortcuts

Paths are relative to the CMS web directory. Administration/private content require the normal authorization.

| URL | Purpose |
| --- | --- |
| `index.php` | Public home. |
| `index.php?p=my-slug` | Published page/post. |
| `index.php?lang=fr` / `index.php?lang=en` | Language selection. |
| `index.php?q=word` | Search posts. |
| `index.php?feed=1` | Show the HTML feed even when a home page is configured. |
| `index.php?feed=1&page=2` | Second feed page. |
| `index.php?preview=CONTENT_ID` | Owner-only preview. |
| `login.php` | Sign in. |
| `login.php?mode=recovery` | Offline-code recovery. |
| `admin.php` | Dashboard. |
| `admin.php?view=posts` / `admin.php?view=pages` | Posts / pages. |
| `admin.php?view=editor` | New content editor. |
| `admin.php?view=media` | Media library. |
| `admin.php?view=themes` / `admin.php?view=plugins` | Themes / plugins. |
| `admin.php?view=settings` | Profile and site settings. |
| `admin.php?view=security` | Security and logs. |
| `admin.php?view=tools` | Backups, restore and WXR import. |
| `admin.php?view=plugin-atelier` | Workspace, when active. |
| `admin.php?view=plugin-pass` | PASS connection, when active. |
| `admin.php?view=plugin-wp-porter` | WordPress Porter, when installed/active. |
| `media.php?id=MEDIA_ID` | Read media according to visibility. |
| `media.php?id=MEDIA_ID&download=1` | Request download. |
| `index.php?cms=sitemap` | SEO XML sitemap. |
| `index.php?cms=rss` | SEO RSS feed. |

Sitemap/RSS require active SEO, a configured canonical URL and `noindex` disabled. `feed=1` is the HTML feed, not RSS.

| Shortcut | Action |
| --- | --- |
| Ctrl+K / Cmd+K | Open the admin search palette. |
| Escape | Close the open dialog. |
| Up/down arrows then Enter | Navigate palette results. |
| Ctrl+S / Cmd+S | Save within the native content editor. |

Bundled shortcode: `[pass]`, with PASS connection active and configured. Other shortcodes come from activated plugins.

## WordPress Porter

Assuming installation under `content/plugins/wp-porter`, run from the CMS root:

```sh
php content/plugins/wp-porter/bin/porter.php --help
php content/plugins/wp-porter/bin/porter.php analyze /path/theme.zip /private/path/report.json
php content/plugins/wp-porter/bin/porter.php convert /path/plugin.zip /private/path/native.zip --id ported-module --name "My module"
php content/plugins/wp-porter/bin/examples.php /path/new-examples-directory
php content/plugins/wp-porter/tests/run.php
```

| Command / option | Purpose |
| --- | --- |
| `analyze` or `analyse` | Produce a report; without a report path, print JSON to the terminal. |
| `convert` | Generate a limited native ZIP or an explicit porting draft. |
| `--type auto`, `--type theme`, `--type plugin` | Automatic detection or explicit source type. |
| `--id` | Native ID, 2–51 characters: initial lowercase letter, then lowercase letters/digits/hyphens. |
| `--name` | Generated module name. |
| `examples.php` | Create four synthetic WordPress ZIPs in a new directory. |
| `tests/run.php` | Run the converter CLI suite. |

From the extracted plugin folder alone, use short paths: `php bin/porter.php ...`, `php bin/examples.php ...`, `php tests/run.php`. This CLI can operate without initializing a CMS. Existing output files are refused.

`converted` is limited to implemented rules; `manual` is a draft requiring work. Exit code 0 confirms successful analysis/generation, not complete WordPress compatibility. Complex business logic, Gutenberg and WooCommerce require porting. Imported PHP is not executed by analysis.

The admin screen keeps at most three private results. Expiry is enforced after 24 hours on the next screen visit/result operation; no background cleanup runs. Results can remain after deactivation until subsequent or manual cleanup.

## Development

### PHP and JavaScript syntax

```sh
php -l core/Store.php
find . -name '*.php' -not -path './storage/*' -not -path './vendor/*' -not -path './node_modules/*' -print0 | xargs -0 -n1 php -l
node --check assets/admin.js
node --check assets/site.js
```

`php -l` checks syntax without executing the file. Node is needed only for the two JavaScript checks above.

### Extra GitHub-kit tools

These are in the kit-prepared source repository, not the original 1.1.0 installable ZIP:

```sh
python3 tools/check_repo.py
python3 tests/run.py
python3 tests/run.py --php /path/to/php
python3 tests/run.py --report test-results/report.json
```

`check_repo.py` checks source hygiene/local links. `tests/run.py` works on temporary source/data. GD JPEG and WebP support is needed for the tests. On Windows, use `python` or `py -3` if appropriate for your installation.

For a future release that is **already updated and committed**, with `VV_VERSION` exactly `1.1.1`:

```sh
python3 tools/build_release.py --version 1.1.1
```

The tool requires a clean Git tree and writes ZIP/checksum to `dist/`. Published archives remain immutable: do not replace an original 1.1.0 ZIP with a different rebuild.

### Native theme/plugin API

| Function | Role |
| --- | --- |
| `e($text)` | Escape HTML text. |
| `t($fr, $en)` / `lang()` | FR/EN text and current language. |
| `url($file, $parameters)` | Build a local URL, including subdirectory. |
| `vv_shortcode($tag, $callback)` | Register a simple shortcode. |
| `vv_action($name, $callback, $priority)` | Register an action or filter. |
| `vv_do($name, ...$arguments)` | Execute an action. |
| `vv_filter($name, $value, ...$arguments)` | Apply registered filters and return the value. |
| `vv_option($module, $key, $default)` | Read a module option. |
| `$app->adminPage(...)` | Register an administration page. |
| `$app->store->change(...)` | Write through a native transaction. |
| `$app->refresh()` | Refresh the read snapshot. |

Module PHP files need `defined('VV_ROOT') || exit;`. Ordinary plugin data belongs under `plugin_data[id]`; do not nest store transactions. See source `sdk/API.md` for full hooks/examples. PHP modules are trusted code with the hosting process permissions.

## Administration actions

| Need | Location |
| --- | --- |
| Export / restore editorial data | Tools & backups. |
| Create a restore point | Tools & backups. |
| Import WordPress pages/posts | WXR import under Tools & backups. |
| Enable maintenance | Profile & site. |
| Install / activate themes or plugins | Themes / Plugins. |
| Change owner access | Security. |
| Download logs | Security. |

These actions use owner authorization, POST, CSRF and, where required, current-password checks. There are no corresponding native CLI commands in this release.

Portable backups include content/media but exclude owner access, server secrets and code. They do not restore prior content revision history. Full rollback requires a coherent private copy of engine and all storage. Keep storage, backups, keys, passwords and recovery codes out of GitHub.

## Publish this wiki page

Open the repository's **Wiki**, create **CMS Commands**, keep **Markdown** editing mode, paste this document and save. Use `Commandes-CMS.md` as the separate French page.

For Git editing, first create an initial wiki page on GitHub, then:

```sh
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.wiki.git
cd YOUR_REPOSITORY.wiki
```

Copy the Markdown files into this directory, then:

```sh
git add Commandes-CMS.md CMS-Commands.md
git commit -m "Document CMS commands in French and English"
git push
```

The wiki is a different repository from the application source. These commands do not require GitHub CLI (`gh`).

## Sources for this reference

- Supplied code: `bin/console.php`, `core/bootstrap.php`, `core/Store.php`, `core/Logger.php`, `index.php`, `media.php`, `sdk/API.md`, `compose.yaml` and WordPress Porter 1.0.0 scripts.
- Kit tools: `tools/check_repo.py`, `tools/build_release.py`, `tests/run.py`.
- [GitHub — adding or editing wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).
- [SQLite command-line interface](https://sqlite.org/cli.html).
- [SQLite PRAGMA checks](https://sqlite.org/pragma.html).



# Commandes et références de VoilaVoila CMS

Référence pour **VoilaVoila CMS 1.1.0**, l’extension facultative **WordPress Porter 1.0.0** et les outils du kit GitHub. Vérifiée dans les fichiers livrés le 25 octobre 2026.

Les exemples de terminal utilisent macOS/Linux et partent de la racine du CMS, là où se trouvent `index.php`, `admin.php` et `bin/`. Remplacez les chemins et identifiants d’exemple par les vôtres.

## Sommaire

1. [Commandes natives](#commandes-natives)
2. [PHP et prérequis](#php-et-prérequis)
3. [Stockage et variables](#stockage-et-variables)
4. [Démarrer en local](#démarrer-en-local)
5. [Installation et récupération](#installation-et-récupération)
6. [Migration vers SQLite](#migration-vers-sqlite)
7. [Journaux](#journaux)
8. [Diagnostics SQLite](#diagnostics-sqlite)
9. [Docker](#docker)
10. [URLs et raccourcis](#urls-et-raccourcis)
11. [WordPress Porter](#wordpress-porter)
12. [Développement](#développement)
13. [Actions dans l’administration](#actions-dans-ladministration)
14. [Publier cette page dans le wiki](#publier-cette-page-dans-le-wiki)

## Commandes natives

La console est `bin/console.php`.

| Commande | Utilité | Effet à connaître |
| --- | --- | --- |
| `php bin/console.php` | Afficher l’aide | Même aide avec `php bin/console.php help`. |
| `php bin/console.php status` | Afficher version, PHP, chemin SQLite, état installé, nombres de contenus/médias et extensions PHP | L’initialisation du stockage a lieu avant l’affichage. |
| `php bin/console.php install-key` | Afficher la clé de première installation | Disponible uniquement avant l’installation du propriétaire. |
| `php bin/console.php migrate` | Initialiser ou migrer le stockage avec le moteur 1.1 | Utiliser après remplacement du moteur et sauvegarde complète. |
| `php bin/console.php reset-owner` | Changer le mot de passe du propriétaire depuis le serveur | Révoque les sessions, renouvelle le code de récupération et remet les limites d’accès à zéro. |
| `php bin/console.php safe-mode` | Rétablir une configuration de dépannage | Désactive toutes les extensions et sélectionne Profil Or, de façon persistante. |

**Important : toutes les commandes de cette console chargent le moteur.** Sur un stockage vide, même l’aide ou `status` peut créer la base SQLite, les dossiers techniques et la clé d’installation. En présence d’un état 1.0, cette initialisation peut lancer sa migration. Vérifiez le dossier courant et `VV_STORAGE_PATH` avant utilisation.

L’aide imprimée de la version 1.1.0 ne mentionne pas `migrate`, bien que cette commande soit implémentée. La console ne fournit pas de commande native d’export, restauration, création de page, activation individuelle de plugin ou création d’utilisateur supplémentaire.

## PHP et prérequis

Ces commandes interrogent PHP sans démarrer le CMS :

```sh
php -v
php -m
php --ini
command -v php
```

| Élément | Usage |
| --- | --- |
| PHP 8.3+ | Moteur du CMS ; utiliser une branche maintenue avec ses correctifs. |
| DOM, mbstring, fileinfo, pdo_sqlite | Prérequis du moteur 1.1. |
| GD avec les codecs utilisés | Validation des imports JPG/JPEG, PNG et WebP. |
| ZIP | Modules et sauvegardes en archive. |
| Tokenizer | Analyse PHP par WordPress Porter. |
| Programme `sqlite3` | Facultatif, pour les diagnostics SQL du terminal ; distinct de `pdo_sqlite`. |
| Python et Node | Facultatifs pour les vérifications de développement du kit GitHub. |

La configuration PHP CLI peut différer de celle d’Apache/PHP-FPM. `php --ini` décrit le PHP du terminal. Si `status` s’arrête avant son résumé, utilisez `php -m` et `php --ini` : le moteur refuse les extensions obligatoires absentes. Sans accès SSH/CLI sur l’hébergement, utilisez les écrans d’administration et SFTP.

## Stockage et variables

Par défaut, les données se trouvent dans `storage/` sous la racine du CMS.

| Variable | Rôle |
| --- | --- |
| `VV_STORAGE_PATH` | Chemin absolu du stockage privé ; à partager entre le site et les commandes CLI. |
| `VV_TRUSTED_PROXIES` | IP exactes des proxys autorisés à transmettre le protocole HTTPS, séparées par des virgules. Ce paramètre n’accepte pas une liste CIDR. |

Exemple pour une commande avec un stockage existant hors racine Web :

```sh
VV_STORAGE_PATH='/chemin/prive/voilavoila' php bin/console.php status
```

Pour garder ce chemin dans la session du terminal :

```sh
export VV_STORAGE_PATH='/chemin/prive/voilavoila'
php bin/console.php status
```

Déplacer un site exige de déplacer **tout** son stockage avant de modifier le chemin. Un mauvais chemin peut initialiser un stockage neuf. Ne renseignez `VV_TRUSTED_PROXIES` que si vous utilisez réellement un proxy dont vous contrôlez les en-têtes ; ce paramètre ne crée pas HTTPS.

Les chemins `storage/...` ci-dessous supposent le stockage par défaut. Adaptez-les si `VV_STORAGE_PATH` est défini.

## Démarrer en local

Depuis le dossier du CMS :

```sh
php -d memory_limit=256M -d upload_max_filesize=64M -d post_max_size=70M -S 127.0.0.1:8787 router.php
```

Ouvrir `http://127.0.0.1:8787/install.php` pour une installation neuve, ou `http://127.0.0.1:8787/admin.php` pour un site déjà installé. Garder le terminal ouvert ; **Ctrl+C** arrête ce serveur.

Le serveur PHP intégré sert aux essais locaux. Un site public exige un hébergement PHP avec HTTPS et une protection du stockage adaptée à Apache/Nginx.

Lanceur macOS, si PHP est déjà installé :

```sh
chmod u+x Lancer-Mac.command
./Lancer-Mac.command
```

Le lanceur vérifie l’état, tente d’afficher la clé de première installation, ouvre le navigateur et démarre le serveur. Le message « Le CMS est déjà installé » est normal si un propriétaire existe. Le double-clic macOS n’a pas été validé dans l’environnement de préparation.

## Installation et récupération

### Première installation

```sh
php bin/console.php install-key
```

Reporter la clé dans `install.php`, créer le propriétaire et conserver hors ligne le code de récupération affiché. Sur un hébergement sans terminal, ouvrir l’installateur puis récupérer `storage/setup-key.php` par SFTP : la clé suit la première ligne de protection PHP.

Une installation terminée supprime la clé et verrouille l’installateur. `install-key` renvoie alors une erreur, ce qui est attendu.

### Mot de passe perdu avec accès serveur

```sh
php bin/console.php reset-owner
```

Saisir le nouveau mot de passe à l’invite : **14 à 72 octets**. La commande modifie l’accès existant et affiche un nouveau code de récupération à garder hors ligne. Sur terminal interactif, la saisie masquée repose sur `stty` ; privilégier un terminal POSIX/SSH.

Sans accès serveur, utiliser le code hors ligne sur `login.php?mode=recovery`. Ce code est à usage unique et remplacé après récupération. Aucun e-mail automatique de réinitialisation n’est prévu.

### Extension ou thème défaillant

Pour ignorer les extensions pendant une seule requête d’administration :

```text
admin.php?view=plugins&safe=1
```

Pour modifier durablement la configuration :

```sh
php bin/console.php safe-mode
```

Les contenus sont conservés. Réactiver ensuite les extensions et choisir le thème voulu depuis l’administration. Les téléchargements/analyses de WordPress Porter sont indisponibles tant que cette extension est désactivée.

## Migration vers SQLite

La commande suivante appartient au **moteur 1.1**, à exécuter après sa copie :

```sh
php bin/console.php migrate
php bin/console.php status
```

Ordre conseillé : export éditorial, copie privée complète moteur/stockage, maintenance, fermeture des éditeurs, activation de `pdo_sqlite`, remplacement du moteur en préservant stockage et modules personnalisés, puis migration avec le bon `VV_STORAGE_PATH`.

La migration peut aussi se produire automatiquement à l’ouverture du moteur 1.1. Le compte, les contenus/révisions, paramètres et liens média sont conservés. Une image déjà reconstruite en PNG par la version 1.0 reste un PNG.

Pour un retour arrière, restaurer ensemble le moteur 1.0 et sa copie complète de stockage antérieure à la migration. Remettre uniquement le code 1.0 ne récupère pas les nouvelles écritures SQLite.

## Journaux

| Fichier | Contenu |
| --- | --- |
| `storage/logs/access.txt` | Requêtes PHP du CMS : date UTC, méthode, chemin sans paramètres, statut, IP directe et durée. |
| `storage/logs/error.txt` | Erreurs PHP et applicatives capturées. |
| `access.1.txt` à `access.3.txt` | Archives du journal d’accès. |
| `error.1.txt` à `error.3.txt` | Archives du journal d’erreur. |

Afficher les dernières lignes ou suivre les nouvelles écritures :

```sh
tail -n 100 storage/logs/error.txt
tail -n 100 storage/logs/access.txt
tail -F storage/logs/error.txt
```

**Ctrl+C** arrête le suivi. Rotation indépendante à 5 Mio, avec fichier courant et trois archives. Les ressources statiques et requêtes bloquées avant PHP relèvent des journaux de l’hébergement. Les appels CLI ne deviennent pas des accès HTTP dans `access.txt`.

Sans SSH : **Sécurité → Journaux texte séparés** permet de télécharger chaque journal. Conserver les extraits partagés anonymisés ; les journaux bruts et codes d’accès ne doivent pas être publiés dans le wiki.

## Diagnostics SQLite

Ces exemples utilisent le programme facultatif `sqlite3` en **lecture seule**. Le CMS fonctionne avec PDO SQLite même si cette commande n’est pas installée.

```sh
sqlite3 -version
sqlite3 -readonly storage/cms.sqlite ".tables"
sqlite3 -readonly storage/cms.sqlite ".schema contents"
sqlite3 -readonly storage/cms.sqlite "PRAGMA integrity_check;"
sqlite3 -readonly storage/cms.sqlite "PRAGMA foreign_key_check;"
sqlite3 -readonly storage/cms.sqlite "SELECT type, status, COUNT(*) AS total FROM contents GROUP BY type, status;"
```

`integrity_check` renvoie `ok` si les contrôles effectués ne trouvent pas d’anomalie. `foreign_key_check` ne renvoie aucune ligne en l’absence de violation détectée. Ces vérifications ne remplacent pas une sauvegarde complète.

| Table | Rôle |
| --- | --- |
| `contents` | Pages et articles ; types `page` et `post`. |
| `revisions` | Versions antérieures des contenus. |
| `cms_state` | Propriétaire, réglages, métadonnées médias et autres données applicatives. |

Utiliser l’administration pour modifier les données : une écriture SQL directe contourne validations, révisions et protections applicatives.

## Docker

Depuis le dossier contenant `compose.yaml`, avec Docker et Compose installés :

```sh
docker compose up -d --build
docker compose ps
docker compose exec cms php bin/console.php status
docker compose exec cms php bin/console.php install-key
docker compose logs --tail=100 cms
docker compose stop
docker compose start
```

Le service s’appelle `cms`, avec port local `http://127.0.0.1:8787`. `install-key` concerne une installation neuve. `stop` conserve les volumes nommés de données/modules. Les commandes de récupération restent disponibles dans le conteneur en remplaçant la fin de `docker compose exec cms php bin/console.php ...` par la commande voulue.

La configuration Docker est fournie mais n’a pas été exécutée dans l’environnement de validation. Vérifier les codecs GD JPEG/WebP, HTTPS et les volumes sur le déploiement réel. Les logs Docker et les fichiers `access.txt`/`error.txt` sont des sources distinctes.

## URLs et raccourcis

Les chemins suivants sont relatifs au dossier Web du CMS. L’administration et les contenus privés exigent les autorisations habituelles.

| URL | Usage |
| --- | --- |
| `index.php` | Accueil public. |
| `index.php?p=mon-slug` | Ouvrir une page ou un article publié. |
| `index.php?lang=fr` / `index.php?lang=en` | Choisir la langue. |
| `index.php?q=mot` | Rechercher dans les articles. |
| `index.php?feed=1` | Afficher le fil même si une page d’accueil est choisie. |
| `index.php?feed=1&page=2` | Deuxième page du fil. |
| `index.php?preview=ID_CONTENU` | Aperçu réservé au propriétaire. |
| `login.php` | Connexion. |
| `login.php?mode=recovery` | Récupération par code hors ligne. |
| `admin.php` | Tableau de bord. |
| `admin.php?view=posts` / `admin.php?view=pages` | Articles / pages. |
| `admin.php?view=editor` | Nouvel éditeur de contenu. |
| `admin.php?view=media` | Médiathèque. |
| `admin.php?view=themes` / `admin.php?view=plugins` | Thèmes / extensions. |
| `admin.php?view=settings` | Profil et site. |
| `admin.php?view=security` | Sécurité et journaux. |
| `admin.php?view=tools` | Sauvegardes, restauration et import WXR. |
| `admin.php?view=plugin-atelier` | Atelier, si actif. |
| `admin.php?view=plugin-pass` | Connexion PASS, si active. |
| `admin.php?view=plugin-wp-porter` | Convertisseur WordPress, si installé et actif. |
| `media.php?id=ID_MEDIA` | Lire un média selon sa visibilité. |
| `media.php?id=ID_MEDIA&download=1` | Demander son téléchargement. |
| `index.php?cms=sitemap` | Sitemap XML fourni par SEO. |
| `index.php?cms=rss` | Flux RSS fourni par SEO. |

Sitemap/RSS exigent SEO actif, URL canonique configurée et option `noindex` désactivée. `feed=1` désigne le fil HTML et non le RSS.

| Raccourci | Action |
| --- | --- |
| Ctrl+K / Cmd+K | Ouvrir la palette de recherche de l’administration. |
| Échap | Fermer la boîte de dialogue ouverte. |
| Flèches haut/bas puis Entrée | Parcourir les résultats de la palette. |
| Ctrl+S / Cmd+S | Enregistrer dans l’éditeur de contenu natif. |

Shortcode livré : `[pass]`, si Connexion PASS est active et configurée. Les autres shortcodes viennent des extensions activées.

## WordPress Porter

Cette section suppose l’extension installée dans `content/plugins/wp-porter`. Depuis la racine du CMS :

```sh
php content/plugins/wp-porter/bin/porter.php --help
php content/plugins/wp-porter/bin/porter.php analyze /chemin/theme.zip /chemin/prive/rapport.json
php content/plugins/wp-porter/bin/porter.php convert /chemin/plugin.zip /chemin/prive/natif.zip --id ported-module --name "Mon module"
php content/plugins/wp-porter/bin/examples.php /chemin/nouveau-dossier-exemples
php content/plugins/wp-porter/tests/run.php
```

| Commande / option | Rôle |
| --- | --- |
| `analyze` ou `analyse` | Produire un rapport ; sans chemin de rapport, afficher le JSON dans le terminal. |
| `convert` | Générer un ZIP natif limité ou un projet à finaliser. |
| `--type auto`, `--type theme`, `--type plugin` | Détection automatique ou choix explicite du type. |
| `--id` | Identifiant natif, 2 à 51 caractères : lettre minuscule initiale, puis minuscules/chiffres/tirets. |
| `--name` | Nom du module généré. |
| `examples.php` | Créer quatre ZIP WordPress fictifs dans un dossier neuf. |
| `tests/run.php` | Exécuter la suite CLI du convertisseur. |

Depuis le dossier de l’extension seule, utiliser les chemins courts `php bin/porter.php ...`, `php bin/examples.php ...` et `php tests/run.php`. La CLI du convertisseur peut fonctionner sans initialiser un CMS. Elle refuse les sorties existantes.

`converted` signifie portage limité aux règles implémentées ; `manual` signifie brouillon à finaliser. Un code de sortie 0 confirme la génération/analyse, pas une compatibilité WordPress complète. Les fonctions métier complexes, Gutenberg et WooCommerce demandent un portage. Les fichiers PHP importés ne sont pas exécutés par l’analyseur.

Dans l’administration, trois résultats privés sont gardés au maximum. Expiration à 24 heures lors de la prochaine ouverture/opération, sans tâche de nettoyage en arrière-plan. Les résultats peuvent rester présents après désactivation jusqu’à nettoyage ultérieur ou manuel.

## Développement

### Syntaxe PHP et JavaScript

```sh
php -l core/Store.php
find . -name '*.php' -not -path './storage/*' -not -path './vendor/*' -not -path './node_modules/*' -print0 | xargs -0 -n1 php -l
node --check assets/admin.js
node --check assets/site.js
```

`php -l` analyse la syntaxe sans exécuter le fichier. Node est nécessaire uniquement pour les deux contrôles JavaScript ci-dessus.

### Outils supplémentaires du kit GitHub

Ils sont présents dans le dépôt préparé avec le kit, pas dans le ZIP d’installation 1.1.0 d’origine :

```sh
python3 tools/check_repo.py
python3 tests/run.py
python3 tests/run.py --php /chemin/vers/php
python3 tests/run.py --report test-results/report.json
```

`check_repo.py` vérifie l’hygiène des sources et les liens locaux. `tests/run.py` utilise une copie et des données temporaires. Pour les tests, GD doit proposer JPEG et WebP. Sous Windows, adapter `python3` à `python` ou `py -3` selon l’installation.

Pour une future version **déjà modifiée et commitée**, dont `VV_VERSION` vaut exactement `1.1.1` :

```sh
python3 tools/build_release.py --version 1.1.1
```

L’outil demande un arbre Git propre et produit ZIP/empreinte dans `dist/`. Une version publiée garde ses archives immuables : ne remplacez pas un ZIP 1.1.0 par une nouvelle construction différente.

### API native pour extensions et thèmes

| Fonction | Rôle |
| --- | --- |
| `e($texte)` | Échapper du texte HTML. |
| `t($fr, $en)` / `lang()` | Texte FR/EN et langue courante. |
| `url($fichier, $parametres)` | Construire une URL locale, sous-dossier compris. |
| `vv_shortcode($tag, $callback)` | Enregistrer un shortcode simple. |
| `vv_action($nom, $callback, $priorite)` | Enregistrer une action ou un filtre. |
| `vv_do($nom, ...$arguments)` | Exécuter une action. |
| `vv_filter($nom, $valeur, ...$arguments)` | Appliquer les filtres enregistrés et obtenir la valeur. |
| `vv_option($module, $cle, $defaut)` | Lire une option du module. |
| `$app->adminPage(...)` | Ajouter un écran d’administration. |
| `$app->store->change(...)` | Écrire l’état dans une transaction native. |
| `$app->refresh()` | Rafraîchir l’instantané de lecture. |

Les fichiers PHP des modules exigent `defined('VV_ROOT') || exit;`. Les données ordinaires d’une extension se rangent dans `plugin_data[identifiant]` ; pas de transaction imbriquée. Voir `sdk/API.md` dans les sources pour les hooks et exemples complets. Le PHP d’un module est du code de confiance avec les droits de l’hébergement.

## Actions dans l’administration

| Besoin | Emplacement |
| --- | --- |
| Exporter / restaurer les contenus | Outils & sauvegardes. |
| Créer un point de restauration | Outils & sauvegardes. |
| Importer des pages/articles WordPress | Import WXR dans Outils & sauvegardes. |
| Passer en maintenance | Mon profil & site. |
| Installer / activer un thème ou plugin | Thèmes / Extensions. |
| Modifier l’accès propriétaire | Sécurité. |
| Télécharger les journaux | Sécurité. |

Ces actions utilisent les contrôles d’accès, POST, CSRF et, selon l’opération, le mot de passe courant. Il n’existe pas de commande CLI native correspondante dans la version décrite.

Une sauvegarde portable contient les contenus et médias, mais exclut accès propriétaire, secrets serveur et code. Elle ne restaure pas l’historique des révisions. Pour un retour complet, conserver une copie privée cohérente du moteur et de tout son stockage. Ne publiez ni `storage`, ni sauvegardes, clés, mots de passe ou codes de récupération dans GitHub.

## Publier cette page dans le wiki

Depuis le dépôt GitHub : ouvrir **Wiki**, créer une page **Commandes CMS**, garder le mode **Markdown**, coller ce document et enregistrer. Une seconde page peut recevoir `CMS-Commands.md` pour l’anglais.

Si vous préférez Git, créer d’abord une première page du wiki sur GitHub, puis :

```sh
git clone https://github.com/VOTRE_PSEUDO/VOTRE_DEPOT.wiki.git
cd VOTRE_DEPOT.wiki
```

Copier les fichiers Markdown dans ce dossier puis :

```sh
git add Commandes-CMS.md CMS-Commands.md
git commit -m "Document CMS commands in French and English"
git push
```

Le wiki est un dépôt distinct de celui du code. Ces commandes ne nécessitent pas GitHub CLI (`gh`).

## Sources de cette référence

- Code livré : `bin/console.php`, `core/bootstrap.php`, `core/Store.php`, `core/Logger.php`, `index.php`, `media.php`, `sdk/API.md`, `compose.yaml` et scripts de WordPress Porter 1.0.0.
- Outils du kit : `tools/check_repo.py`, `tools/build_release.py`, `tests/run.py`.
- [GitHub — ajouter ou modifier une page wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).
- [SQLite — interface en ligne de commande](https://sqlite.org/cli.html).
- [SQLite — contrôles PRAGMA](https://sqlite.org/pragma.html).

