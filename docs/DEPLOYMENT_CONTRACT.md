# Deployment Contract

> Révision 2026-12-10 : déploiement par profil venue / entité / compte / produit. La distribution commerciale ne garantit pas l'accès aux dérivés ; installation paper/read-only par défaut. Chaque profil live doit passer les gates du [contrat adaptateurs](EXCHANGE_ADAPTER_CONTRACT.md). Aucun changement de pays, proxy ou type de compte pour contourner les règles.

Version : 1.0
Statut : contrat de déploiement cible, à appliquer avant argent réel.

---

## 1) Décision

Le déploiement Funding Bot doit combiner deux blocs :

1. **Produit vendable** : Docker / `.tar.zst`, install 1 commande, licence online, anti-partage, révocation, paiement BTCPay, livraison automatique.
2. **Readiness production** : GitHub propre, CI, security scans, DB migrations/RLS/backups, workers séparés, staging/prod, monitoring et rollback.
3. **Protection IP réaliste** : source absent du package prod, coeur critique compilé, watermark, licence online et révocation.

Le bloc produit seul vend le bot, mais ne suffit pas pour opérer de l’argent réel. Le bloc production seul sécurise l’ingénierie, mais ne règle pas la distribution commerciale. Le choix final est donc hybride.

---

## 2) Matrice de qualité attendue

| Bloc | Niveau attendu | Gate avant prod |
|---|---|---|
| GitHub | branches propres, commits atomiques, tags release, README, `.env.example` | aucune release sans docs synchronisées |
| GitHub Actions | lint, format check, typecheck, tests, build, Docker smoke | CI verte obligatoire |
| Security | secret scan, Dependabot, CodeQL, Docker scan, permissions minimales | aucun secret/critical vuln ignoré |
| IP protection | source absent, coeur compilé, watermark, révocation | package non livrable si source sensible présent |
| Docker | Dockerfile prod multi-stage, non-root, healthcheck, compose local/client | image buildée et lancée en smoke test |
| DB | migrations, seed, RLS, indexes, idempotence, backups | migration dry-run + restore drill |
| Workers | API, webhook, delivery, ops cron séparés | `/v1/verify` indépendant des tâches lentes |
| Deploy | local, staging, prod | staging 24/7 paper validé |
| Monitoring | Sentry, logs structurés, uptime, alertes | incident visible en moins de 5 min |
| Backups | Supabase backups + procédure restore | restauration testée avant prod |
| Rollback | Git tag, image versionnée, Render rollback, DB plan | rollback testé sur staging |

---

## 3) Architecture cible

```text
Wix payment page
  -> POST /v1/order/create
      -> BTCPay invoice
          -> POST /v1/btcpay/webhook
              -> orders.status=fulfilled
              -> licenses.insert(...)
              -> delivery-worker email/download

Funding Bot client
  -> install.sh
  -> docker compose up -d
  -> POST /v1/verify at boot and every LICENSE_CHECK_SEC
  -> RISK_OFF + close best effort if licence becomes invalid
```

Services côté serveur :

- `license-api` : `/v1/verify`, `/v1/order/status`, `/health`.
- `payment-webhook` : réception BTCPay, signature, idempotence.
- `delivery-worker` : email, lien expirable, génération licence.
- `ops-cron` : expirations, audit, backup checks, cleanup.

---

## 4) Repo & CI

### 4.1 GitHub

- `main` stable et vendable.
- branches `feature/*`, `fix/*`, `experiment/*`.
- tags `vX.Y.Z` alignés avec l’image Docker.
- pas de secrets dans l’historique.
- `.env.example` exhaustif.

### 4.2 GitHub Actions

Workflow minimal :

1. checkout ;
2. install deps ;
3. lint ;
4. format check ;
5. typecheck ;
6. tests unitaires ;
7. tests intégration critiques ;
8. build package ;
9. build Docker ;
10. smoke test Docker ;
11. security scans.

Politique : une CI rouge bloque merge/release.

### 4.3 Sécurité CI

- `GITHUB_TOKEN` en read par défaut.
- élévation de permissions job par job.
- secrets uniquement dans GitHub Secrets ou Render/Supabase, jamais dans les fichiers.
- actions tierces pinées ou explicitement contrôlées.

---

## 5) Docker & client package

Voir aussi : [`IP_PROTECTION_CONTRACT.md`](IP_PROTECTION_CONTRACT.md)

### 5.1 Dockerfile prod

Exigences :

- build reproductible ;
- image runtime minimale ;
- user non-root ;
- healthcheck ;
- pas de secrets copiés dans l’image ;
- logs vers stdout/stderr + volumes persistants.
- source stratégie/exécution absent de l’image prod.

### 5.2 docker-compose local/client

Volumes :

- `runs/` : logs, replay, rapports ;
- `ledger/` : SQLite, idempotence, recovery.

### 5.3 Livraison offline

```bash
docker build -t funding-bot:VERSION .
docker save funding-bot:VERSION | zstd -19 -o funding-bot-VERSION.tar.zst
```

Installation :

```bash
chmod +x install.sh
./install.sh
```

`install.sh` demande :

- `LICENSE_KEY`
- `<VENUE>_API_KEY` (si requis)
- `<VENUE>_API_SECRET` (si requis)
- `TELEGRAM_BOT_TOKEN` optionnel
- `TELEGRAM_CHAT_ID` optionnel

Puis :

- génère `INSTANCE_ID` ;
- écrit `.env` ;
- charge l’image si nécessaire ;
- lance `docker compose up -d` ;
- affiche health/logs.

### 5.4 Protection IP du package prod

Le package client prod doit être traité comme inspectable. Docker protège la distribution, pas le secret absolu.

Exigences :

- aucun fichier `.py` du coeur stratégie/exécution dans l’image prod ;
- coeur critique compilé via Nuitka ou Cython ;
- PyInstaller seul n’est pas accepté comme protection IP ;
- pas de `.git`, tests, notebooks, datasets privés ou artefacts build ;
- image watermarkée avec `PACKAGE_ID`, `BUILD_ID`, version, commit hash ;
- SHA256 de l’archive conservé côté serveur ;
- package relié à `order_id` / licence via identifiant non réversible.

Gate release :

```bash
docker image save funding-bot:VERSION -o /tmp/funding-bot.tar
# inspection du contenu tar/layers avant livraison
```

La release est bloquée si du source sensible ou un secret apparaît dans l’image.

---

## 6) Licence online

### 6.1 Règle produit

Le bot vérifie la licence :

- au boot ;
- toutes les `LICENSE_CHECK_SEC` secondes.

`MODE=paper` reste soumis à licence, car le produit distribué doit rester contrôlable.

### 6.2 Statuts serveur

| Statut | Sens | Réaction bot |
|---|---|---|
| `ok` | licence valide | continue |
| `ok_admin` | bypass admin | continue |
| `revoked` | révocation distante | `RISK_OFF`, close best effort, stop |
| `expired` | licence expirée | `RISK_OFF`, close best effort, stop |
| `overused` | instance non autorisée | `RISK_OFF`, close best effort, stop |
| `not_found` | licence inconnue | `RISK_OFF`, close best effort, stop |
| unreachable dans grace | serveur indisponible court | stop nouvelles entrées |
| unreachable hors grace | serveur indisponible long | stop |

### 6.3 Anti-partage

- 1 licence = 1 instance active par défaut.
- binding `LICENSE_KEY -> INSTANCE_ID`.
- avant cooldown : nouvelle instance = `overused`.
- après cooldown : `replace` possible si support autorisé.
- reset binding uniquement côté admin.

---

## 7) Paiement & délivrance

### 7.1 Flow client

1. Le client arrive sur Wix.
2. Il choisit une offre.
3. Il renseigne son email.
4. Wix appelle `POST /v1/order/create`.
5. Le backend crée une invoice BTCPay.
6. Le client paie.
7. BTCPay appelle `POST /v1/btcpay/webhook`.
8. Le backend vérifie la signature et l’idempotence.
9. Si invoice settled/complete : licence créée, order fulfilled.
10. La page Merci lit `GET /v1/order/status`.
11. Email fallback envoyé avec licence, lien download et instructions.

### 7.2 Tables minimales

`orders` :

- `order_id` primary key ;
- `email` ;
- `plan` ;
- `btcpay_invoice_id` unique ;
- `status` : `pending`, `paid`, `fulfilled`, `failed` ;
- `license_key` ;
- `download_version` ;
- `created_at` ;
- `fulfilled_at`.

`licenses` :

- `license_key` primary key ;
- `status` : `active`, `revoked`, `expired` ;
- `expires_at` ;
- `plan` ;
- `bound_instance_id` ;
- `bound_updated_at` ;
- `last_seen_at` ;
- `created_at`.

`audit_events` recommandé :

- `event_id` ;
- `event_type` ;
- `subject_id` ;
- `payload_json` ;
- `created_at`.

---

## 8) Supabase

Exigences :

- migrations versionnées sous `infra/supabase/migrations/` ;
- seed minimal dans `infra/supabase/seed.sql`, sans secret ;
- indexes explicites sur `orders.email`, `orders.btcpay_invoice_id`, `licenses.last_seen_at` ;
- RLS activée sur les tables exposées ;
- clé `service_role` uniquement côté backend ;
- `anon` jamais autorisé à lire les licences complètes ;
- backups visibles dans le dashboard ;
- restore drill avant prod.

Politique backup :

- daily backups acceptables au début si RPO <= 24h ;
- PITR recommandé dès qu’une perte de plusieurs heures devient inacceptable ;
- export logique off-site optionnel mais utile avant migrations risquées ;
- restauration testée sur projet séparé ou local quand possible.

---

## 9) Environnements

### 9.1 Local

- Docker + docker-compose.
- `.env` local non commité.
- replay/backtest/paper sans argent réel.

### 9.2 Staging

- même topologie que prod ;
- paper/live-sim 24/7 ;
- clés exchange paper ou sous-compte dédié ;
- alerting actif ;
- licence/paiement testés.

### 9.3 Prod

- compte/sous-compte dédié par venue et entité éligibles ;
- API keys prod séparées ;
- hard limits verrouillés ;
- `MODE=paper` par défaut ;
- `PAPER_MIN_SECONDS=172800` ;
- confirmation live explicite ;
- monitoring actif.

---

## 10) Monitoring & opérations

Minimum :

- Sentry pour FastAPI ;
- logs JSON structurés ;
- `/health` ;
- uptime monitor ;
- alertes Telegram/email ;
- audit events DB ;
- dashboard simple des licences/orders.

Alertes obligatoires :

- licence invalidée ;
- webhook paiement échoué ;
- DB unreachable ;
- service `/v1/verify` down ;
- crash bot ;
- passage `RISK_OFF` ;
- kill switch ;
- backup check échoué.

---

## 11) Rollback

### 11.1 Serveur

- tag Git release ;
- Render deploy associé ;
- rollback Render possible vers dernier deploy sain ;
- auto-deploy désactivé pendant incident si besoin ;
- postmortem avant réactivation auto.

### 11.2 Client

- image Docker versionnée ;
- `.tar.zst` conservée ;
- `CURRENT_DOWNLOAD_VERSION` repointe vers dernière version saine ;
- install script accepte une version explicite.

### 11.3 DB

- migrations forward-only par défaut ;
- avant migration risquée : backup vérifié ;
- rollback logique = migration corrective ;
- si corruption majeure : restore Supabase/PITR documenté.

---

## 12) Sources vérifiées

Sources primaires consultées pour figer ce contrat :

- GitHub Actions security hardening : https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions
- GitHub Dependabot alerts : https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts
- GitHub secret scanning : https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning
- GitHub CodeQL/code scanning : https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql
- Docker Scout : https://docs.docker.com/scout/
- Nuitka User Manual : https://nuitka.net/user-documentation/user-manual.html
- Cython source files and compilation : https://docs.cython.org/en/latest/src/userguide/source_files_and_compilation.html
- PyInstaller operating mode : https://pyinstaller.org/en/stable/operating-mode.html
- OWASP Bytecode Obfuscation : https://owasp.org/www-community/controls/Bytecode_obfuscation
- OWASP Mobile App Tampering and Reverse Engineering : https://mas.owasp.org/MASTG/0x04c-Tampering-and-Reverse-Engineering/
- OWASP Anti-Reversing Defenses : https://mas.owasp.org/MASTG/0x06j-Testing-Resiliency-Against-Reverse-Engineering/
- Supabase database migrations : https://supabase.com/docs/guides/deployment/database-migrations
- Supabase Row Level Security : https://supabase.com/docs/guides/database/postgres/row-level-security
- Supabase backups/PITR : https://supabase.com/docs/guides/platform/backups
- Render deploys : https://render.com/docs/deploys
- Render rollbacks : https://render.com/docs/rollbacks
- Render background workers : https://render.com/docs/background-workers
- Render cron jobs : https://render.com/docs/cronjobs
- Sentry FastAPI integration : https://docs.sentry.io/platforms/python/integrations/fastapi/
- BTCPay invoices : https://docs.btcpayserver.org/Invoices/
- BTCPay eCommerce/webhook integration : https://docs.btcpayserver.org/Development/ecommerce-integration-guide/

---

## 13) Verdict

Le schéma Render + Supabase + BTCPay + Wix est acceptable pour une V1 vendable **si** les gates CI/security/DB/monitoring/rollback sont traités comme des invariants, pas comme du bonus.

La meilleure option est donc :

```text
Produit vendable minimal
+ CI/security/ops stricts
= déploiement solide
```


## 14) Déploiement multi-venue et dépendances

- Configuration explicite `VENUE_ID`, `VENUE_ENTITY_ID`, `ACCOUNT_PROFILE_ID`, `ADAPTER_ID`, `MODE=paper`. Secrets distincts par compte/venue, scopes minimaux, aucun retrait automatique, passphrase/signature optionnelle selon adaptateur ; jamais dans logs/artefacts/support. Exemple `.env` sans credentials ni endpoint Binance par défaut. Validation des endpoints officiels et de la région/entité.
- Ledger, journaux, run manifests et accès client isolés et namespacés ; aucun capital implicitement mutualisé entre venues. Redémarrage : statut droits/metadata frais, réconciliation ordres/fills/balances/marge, aucune nouvelle entrée si inconnu. Lifecycle monitor et contrôle entitlement réévalués périodiquement. Stopper les nouvelles entrées si retrait d'autorisation ; procédure opérateur conforme pour exposition existante, pas de contournement.
- NautilusTrader : candidat technique uniquement, vérifier version/licence LGPL-3.0 et obligations de linking, redistribution, avis, source des modifications et possibilité de remplacement selon architecture avant distribution Docker ; alternatives SDK officiel. D-Tale/Alphalens/QuantStats et autres outils de recherche ne doivent pas être embarqués dans le runtime client sans nécessité démontrée et revue de licence. SBOM, pin exact, scan CVE, vérification des dépendances transitives et preuve de build.
- Paper 48h minimum par profil, tests de reboot et isolation, comparaison funding/fees et marge ; activation live explicite uniquement après revue de données et conformité. Les résultats d'un profil ne valident pas automatiquement un autre.


## 15) Gate des contrats individuels

Le [MODULE_INDEX](specs/MODULE_INDEX.md) et [BenchmarkProtocol](specs/BenchmarkProtocol.md) définissent le pack d'admission de chaque profil. En particulier : CapabilityRegistry (droits/entité/produit), FeeEngine/CollateralEngine/MarginAndLiquidationEngine (preuves exactes), CounterpartyRiskEngine (caps), ExchangeAdapter (reconciliation). Aucune entrée réelle si preuves obligatoires manquantes/expirées. Pas de dépendance de recherche dans runtime par défaut. Paper >=48h par profil, tests critiques, licence et approval sont cumulatifs. Aucun résultat de benchmark ou profil live n'est validé par cette documentation.
