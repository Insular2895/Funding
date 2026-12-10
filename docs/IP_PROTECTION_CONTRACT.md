# IP Protection Contract

> Révision 2026-12-10 : le runtime propriétaire reste séparé des adaptateurs et bibliothèques externes. La protection IP ne doit jamais contrevenir à leurs licences ; aucun framework candidat n'est approuvé pour redistribution.

Version : 1.0
Statut : contrat de protection anti-copie / anti-reverse pour package client.

---

## 1) Position honnête

Il n’existe pas de package client impossible à reverse engineer.

Si le client peut exécuter le logiciel, un attaquant motivé peut l’observer, le patcher, le tracer ou l’extraire avec assez de temps et d’outils. L’objectif Funding Bot n’est donc pas “inviolable”, mais :

- **coûteux** à analyser ;
- **traçable** en cas de fuite ;
- **révocable** à distance ;
- **peu rentable** à partager ou cloner ;
- **sans secrets critiques** côté client.

La règle produit est simple :

```text
On ne vend jamais une promesse d’inviolabilité.
On vend un produit contrôlé, auditable, révocable et suffisamment dur à copier.
```

---

## 2) Menaces couvertes

| Menace | Protection attendue | Garantie |
|---|---|---|
| Client qui partage l’archive | licence + instance binding + watermark | forte contre partage simple |
| Client qui inspecte Docker | source absent + binaire compilé | moyen/fort selon compétence |
| Extraction de code Python | pas de `.py` stratégie dans image prod | fort si gate respecté |
| Patch de la licence | heartbeat + backend + révocation | moyen, car le client reste patchable |
| Revente pirate | watermark + logs + révocation | moyen/fort |
| Reverse engineer avancé | compilation + obfuscation + serveur | jamais impossible |

---

## 3) Profils de distribution

### P0 — Dev interne

- source Python complet ;
- tests ;
- outils debug ;
- jamais vendu.

### P1 — Package client prod par défaut

- image Docker uniquement ;
- pas de repo `.git` ;
- pas de tests ;
- pas de notebooks ;
- pas de fichiers `.py` pour le coeur stratégie/exécution ;
- coeur critique compilé ;
- package watermarké ;
- licence online obligatoire ;
- révocation distante ;
- logs/replay conservés dans volumes.

### P2 — Protection forte si la stratégie devient trop précieuse

- client = agent d’exécution local ;
- coeur de décision sensible côté serveur ;
- le client reçoit uniquement décisions/paramètres signés ou politiques limitées ;
- licence + watermark + monitoring restent actifs.

P2 est plus coûteux à opérer, mais c’est la seule voie vraiment robuste si l’algorithme devient un actif critique.

---

## 4) Build prod recommandé

### 4.1 Gate avant build

- CI verte ;
- tests passés ;
- secret scan passé ;
- Docker scan passé ;
- version Git taguée ;
- `CHANGELOG` / notes release prêts ;
- client/order/licence rattachés à un `PACKAGE_ID`.

### 4.2 Compilation

Choix par défaut recommandé : **Nuitka** pour compiler l’application ou le coeur critique.

Alternative ciblée : **Cython** pour compiler des modules sensibles en extensions `.so` / `.pyd`.

PyInstaller peut servir à packager, mais ne doit pas être considéré seul comme une vraie protection IP : il bundle l’application et ses dépendances autour d’un bootloader, mais garde une logique Python exécutable dans une archive embarquée ou extraite.

### 4.3 Assemblage Docker

L’image prod ne contient que :

- le binaire ou les extensions compilées ;
- les dépendances runtime strictement nécessaires ;
- `docker-compose.yml` client ;
- scripts runtime nécessaires ;
- `README-client.md` ;
- metadata build non sensibles.

L’image prod ne contient jamais :

- source `.py` du coeur stratégie/exécution ;
- tests ;
- `.git` ;
- fichiers `.env` ;
- clés API ;
- notebooks ;
- datasets privés ;
- fichiers temporaires de build ;
- generated `.c` Cython si non nécessaire runtime ;
- symboles/debug quand ils ne sont pas nécessaires.

---

## 5) Watermark

Chaque package livré doit avoir :

- `PACKAGE_ID` unique ;
- `BUILD_ID` ;
- version produit ;
- hash commit ;
- hash licence ou order id non réversible ;
- date de génération ;
- SHA256 de l’archive.

Le watermark doit être présent à plusieurs endroits :

- metadata image Docker ;
- payload licence côté serveur ;
- logs de boot ;
- endpoint `/health` côté bot ;
- audit event côté serveur ;
- éventuellement dans le binaire compilé.

Ne jamais mettre de PII en clair dans le binaire. Utiliser un identifiant ou hash non réversible.

---

## 6) Licence et secrets

Tout secret livré côté client doit être considéré comme compromis.

Donc :

- `LICENSE_API_KEY` côté client est seulement un identifiant de produit/rate-limit, pas un secret de sécurité fort ;
- la vraie décision d’autorisation est côté serveur ;
- les clés de chaque exchange appartiennent au client et restent dans son `.env` local ;
- les secrets serveur restent sur Render/Supabase/BTCPay/GitHub Secrets ;
- aucune clé serveur dans Docker client ;
- aucune règle business critique ne dépend uniquement d’un check local patchable.

---

## 7) Anti-tamper pragmatique

Contrôles acceptés :

- check licence au boot ;
- heartbeat périodique ;
- report `PACKAGE_ID`, `BUILD_ID`, `INSTANCE_ID`, `BOT_VERSION` ;
- hash binaire/image envoyé au serveur si disponible ;
- détection basique de package inconnu ;
- révocation si package fuité ;
- alerting sur usage anormal ;
- cooldown de remplacement d’instance.

Contrôles non considérés comme une sécurité absolue :

- anti-debug local ;
- self-check local ;
- checksum local ;
- obfuscation seule ;
- Docker privé seul ;
- PyInstaller seul.

Ces contrôles peuvent augmenter le coût d’analyse, mais ne remplacent pas licence, backend, monitoring et révocation.

---

## 8) Leak response

Si un package fuit :

1. identifier `PACKAGE_ID` / watermark ;
2. révoquer ou suspendre la licence liée ;
3. désactiver `download_version` concernée si nécessaire ;
4. pousser une nouvelle build ;
5. invalider les anciens liens ;
6. vérifier logs serveur : IP, heartbeat, instances, order ;
7. conserver preuve audit ;
8. contacter client/support selon contrat commercial.

---

## 9) Gates de release

Une release client prod est bloquée si :

- l’image contient des `.py` du coeur stratégie/exécution ;
- l’image contient `.git`, tests ou `.env` ;
- aucun watermark n’est rattaché au package ;
- la licence peut être bypassée sans alerte serveur ;
- le package démarre en live par défaut ;
- aucun `PACKAGE_ID` n’est enregistré côté serveur ;
- aucune procédure de révocation n’a été testée sur staging.

---

## 10) Sources vérifiées

Sources primaires / fiables consultées :

- Docker CLI image commands : https://docs.docker.com/reference/cli/docker/image/
- Nuitka User Manual : https://nuitka.net/user-documentation/user-manual.html
- Cython source files and compilation : https://docs.cython.org/en/latest/src/userguide/source_files_and_compilation.html
- PyInstaller operating mode : https://pyinstaller.org/en/stable/operating-mode.html
- OWASP Bytecode Obfuscation : https://owasp.org/www-community/controls/Bytecode_obfuscation
- OWASP Mobile App Tampering and Reverse Engineering : https://mas.owasp.org/MASTG/0x04c-Tampering-and-Reverse-Engineering/
- OWASP Anti-Reversing Defenses : https://mas.owasp.org/MASTG/0x06j-Testing-Resiliency-Against-Reverse-Engineering/

---

## 11) Verdict

Le niveau recommandé pour Funding Bot V1 est :

```text
Docker prod sans source
+ coeur critique compilé avec Nuitka ou Cython
+ licence online
+ watermark package/client
+ révocation distante
+ monitoring d’usage
= protection réaliste et vendable
```

Si la stratégie devient un actif très sensible :

```text
Passer le coeur décisionnel côté serveur.
```


## 12) Gate licences des adaptateurs et outils R&D

- Maintenir une matrice composant/version/licence/usage/obligations, SBOM, notices, preuve de conformité avant livraison. NautilusTrader (LGPL-3.0 dans la source inspectée) : vérifier précisément le linking, les modifications et les droits des destinataires ; ne pas supposer que le packaging fermé annule les obligations. Si incompatible avec notre distribution, utiliser un SDK officiel adapté ou implémenter l'adaptateur sans copie de code non autorisée.
- Godzilla (Apache-2.0 annoncé) : conserver les notices si du code est réutilisé après revue ; préférence pour les idées et une implémentation indépendante corrigée. Alphalens, QuantStats, D-Tale : recherche isolée, pas de livraison par défaut. Vérifier licences exactes, dépendances transitives et droits des datasets avant chaque release.
- Aucun secret d'exchange, mapping client ni stratégie sensible supplémentaire dans la documentation publique ; aucun accès live activé par ce document.
