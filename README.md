<h1 align="center">Digitopia — Senior Software Engineer</h1>
<h3 align="center">Node.js · TypeScript · Python · Automation · API integrations · MQL5 / MetaTrader 5</h3>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/REST%20APIs-6DBE45?style=for-the-badge" alt="REST APIs"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/>
  <img src="https://img.shields.io/badge/MQL5%20%2F%20MetaTrader%205-8B5CF6?style=for-the-badge" alt="MQL5 / MetaTrader 5"/>
</p>

## Profil

**Senior software engineer** — je conçois, corrige et automatise des systèmes fiables en **Node.js / TypeScript** et **Python**. Une exigence : rien n'est livré sans **test exécuté** ni **CI verte**.

- **Diagnostic & correctifs** — cause racine identifiée, correctif minimal et maintenable, test de non-régression, explication claire.
- **Automatisation** — pipelines de bout en bout : scan, scoring, publication, bots, intégrations API, workflows GitHub Actions.
- **Qualité** — tests automatisés (`node:test`, `pytest`), CI GitHub Actions, revue de code, documentation.
- **Trading / MQL5** — conversions Pine Script → MetaTrader 5, indicateurs et EA sur mesure.

## Stack

| Domaine | Technologies |
|---|---|
| Langages | JavaScript, TypeScript, Python, MQL5 |
| Backend | Node.js, REST APIs, streams, CLI |
| Automatisation | GitHub Actions, bots, scraping, webhooks |
| Qualité | tests automatisés, CI/CD, revue de code |
| Trading | MetaTrader 5, Pine Script → MQL5 |

## Projets sélectionnés

- **[BOUNTY-BROKER](https://github.com/digitopia376-sketch/bounty-board)** — pipeline de courtage de primes open-source 100 % automatisé : scan GitHub, scoring, publication board + Discord, gestion des `/claim`, commissions. Python · GitHub Actions (cron 30 min) · 8 tests pytest · CI · workflows durcis (SHA pinning, permissions minimales).
- **[Pine-MQL5-Express](https://github.com/digitopia376-sketch/pine-mql5-express)** — assistant local de conversion Pine → MQL5 : analyse de complexité, devis automatique, squelette MQL5, rapport qualité. Node.js, zéro dépendance, suite de tests incluse.
- **[node-buffer-safe-concat](https://github.com/digitopia376-sketch/node-buffer-safe-concat)** — `safeConcat` : garde-fous pour `Buffer.concat` / `Buffer.copy` au-delà de 2^32 octets. Test exécuté.
- **[node-pipeline-safe-writable](https://github.com/digitopia376-sketch/node-pipeline-safe-writable)** — `SafeWritable` idempotent contre le double `end` de `stream.pipeline`. Test exécuté.
- **[node-graceful-shutdown-tracker](https://github.com/digitopia376-sketch/node-graceful-shutdown-tracker)** — extinction propre et bornée des processus Node.js. Test exécuté.

### Travaux vérifiés (Gists)

Chaque solution est publiée avec son **test exécuté avant publication** (code + test + résultat) :

- [`Buffer.concat` / `Buffer.copy` produisent des résultats invalides en silence](https://gist.github.com/digitopia376-sketch/960159ba37fbde8271001da3d42ebe4b) — `safeConcat` avec garde-fous
- [`pipeline` appelle `end` deux fois](https://gist.github.com/digitopia376-sketch/2aae75879c72955a324565484488a098) — `SafeWritable` idempotent
- [Deadlock à l'arrêt du processus](https://gist.github.com/digitopia376-sketch/a929bc496366b03d11283bf42fc4e5c7) — `GracefulTracker`, extinction propre et bornée
- [`fs.rm` incohérent avec `force` sous Windows](https://gist.github.com/digitopia376-sketch/c70cf5bf61406ffa292b3331e1f110c7) — wrapper `safeRm` prévisible
- [`--enable-source-maps` trop lent sur les gros fichiers](https://gist.github.com/digitopia376-sketch/7004805ecffc08c1f9782e009f2ac2db) — cache de sourcemaps
- [`Writer` incapable de traiter un `ArrayBuffer`](https://gist.github.com/digitopia376-sketch/5b3672924005561d4a8fe1dfb524af8f) — conversion sûre avant écriture

## Méthode

1. **Comprendre** — reproduction, logs, cause racine.
2. **Corriger** — correctif minimal, lisible, maintenable.
3. **Prouver** — test exécuté + CI verte.
4. **Expliquer** — compte-rendu clair, en français ou en anglais.

## MQL5 — Pine Script → MetaTrader 5

Profil freelance sur [MQL5.com](https://www.mql5.com/en/users/ghilexx91) (pseudo : ghilexx91).

| Service | Livré concrètement | À partir de |
|---|---|---|
| 🔁 **Conversion Pine Script → MT5 (MQL5)** | Source `.mq5` complet et lisible + `.ex5` compilé et testé en MetaEditor + notice d'installation | **60 USD** — devis fixe gratuit après envoi du code |
| 📊 **Indicateur / EA MT5 sur mesure** | Source + fichier compilé, paramètres documentés | Devis gratuit |
| 🔔 **Alertes Telegram** | Option ajoutée à une conversion ou à un EA existant | Sur devis |

## Services

| Service | Résultat concret | À partir de |
|---|---|---|
| 🔍 **Diagnostic + correction de bug** (Node.js / JavaScript) | Cause racine identifiée, correctif commenté et testé | **10 USDT** |
| 🤖 **Script d'automatisation sur mesure** | Scraping, appels API, traitement de fichiers, bots — livré clé en main | Devis gratuit |
| 📄 **Revue de code** | Retour priorisé par sévérité + corrections expliquées | **15 USDT** |

## Contact

- **Demande** : [formulaire client](https://github.com/digitopia376-sketch/digitopia376-sketch/issues/new?template=client-request.yml) ou issue libre sur ce profil.
- **Réponse** : premier avis gratuit (cause probable + plan + prix fixe) avant tout paiement — en français ou en anglais.
- **Paiement** : USDT (BEP20) `0x9e4b905E81B088C379b08596543B7f9c688f50a0` — réseau BEP20 uniquement · PayPal sur demande.

---

<p align="center"><i>Senior Software Engineer — Node.js / TypeScript · Automation · MQL5</i></p>
