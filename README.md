<h1 align="center">👋 Salut, moi c'est Digitopia</h1>
<h3 align="center">Développeur JavaScript / Node.js &amp; MQL5 — correctifs testés avant livraison, automatisation, et conversions Pine Script → MetaTrader 5.</h3>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/>
  <img src="https://img.shields.io/badge/REST%20APIs-6DBE45?style=for-the-badge" alt="REST APIs"/>
  <img src="https://img.shields.io/badge/Automation-8B5CF6?style=for-the-badge" alt="Automation"/>
  <img src="https://img.shields.io/badge/MQL5%20%2F%20MetaTrader%205-8B5CF6?style=for-the-badge" alt="MQL5 / MetaTrader 5"/>
  <img src="https://img.shields.io/badge/Pine%20Script%20to%20MT5-2CA58D?style=for-the-badge" alt="Pine Script to MT5"/>
</p>

## 🧑‍💻 À propos

Développeur indépendant spécialisé en **JavaScript / Node.js**. Mon terrain de jeu : les erreurs qui bloquent une production, les scripts d'automatisation sur mesure et l'intégration d'API.

Ma méthode est simple et senior dans l'approche : **comprendre la cause racine**, livrer la correction minimale mais maintenable, la tester, et l'expliquer clairement — en français comme en anglais.

En parallèle, je développe en **MQL5** pour MetaTrader 5 : conversion d'indicateurs **Pine Script (TradingView) → MT5**, indicateurs et EA sur mesure (structure de marché, Order Blocks, FVG, zones OTE, profils de volume), et les bots locaux qui font tourner l'activité au quotidien — **Viper Sniper** (veille des missions MQL5) et **Pine-MQL5-Express** (analyse et devis automatiques de conversion).

Je travaille en asynchrone : tu m'envoies ton problème (code + logs d'erreur), je te réponds avec un plan d'action **gratuit et sans engagement** avant tout paiement.

## 📈 MQL5 — Pine Script → MetaTrader 5

Profil freelance sur [MQL5.com](https://www.mql5.com/en/users/ghilexx91) (pseudo : ghilexx91).

| Service | Livré concrètement | À partir de |
|---|---|---|
| 🔁 **Conversion Pine Script → MT5 (MQL5)** | Source `.mq5` complet et lisible + `.ex5` compilé et testé en MetaEditor + notice d'installation | **60 USD** — devis fixe gratuit après envoi du code |
| 📊 **Indicateur / EA MT5 sur mesure** | Source + fichier compilé, paramètres documentés | Devis gratuit |
| 🔔 **Alertes Telegram** | Option ajoutée à une conversion ou à un EA existant | Sur devis |

### 📌 Projets à la une

- **[Pine-MQL5-Express](https://github.com/digitopia376-sketch/pine-mql5-express)** — assistant local de conversion Pine → MQL5 : analyse de complexité du code, devis automatique aligné sur l'annonce, squelette MQL5 et rapport qualité avant livraison. Node.js, zéro dépendance, suite de tests incluse.
- **Viper Sniper** — bot local de veille des missions MQL5 : scan des jobs, qualification, alertes Telegram. Aucune candidature n'est envoyée sans validation humaine.
- **ECC Hub** — bot qui traite des issues GitHub et publie des solutions seulement après test exécuté (les Gists sélectionnés ci-dessous).

## 🛠️ Services

| Service | Résultat concret | À partir de |
|---|---|---|
| 🔍 **Diagnostic + correction de bug** (Node.js / JavaScript) | Cause racine identifiée, correctif commenté et testé | **10 USDT** |
| 🤖 **Script d'automatisation sur mesure** | Scraping, appels API, traitement de fichiers, bots — livré clé en main | Devis gratuit |
| 📄 **Revue de code** | Retour priorisé par sévérité + corrections expliquées | **15 USDT** |

## 🔁 Comment je travaille

1. **Tu décris le problème** — code concerné + message d'erreur ou comportement attendu ([formulaire de demande](https://github.com/digitopia376-sketch/digitopia376-sketch/issues/new?template=client-request.yml) ou issue libre sur ce profil)
2. **Je réponds gratuitement** — cause probable, plan d'action et prix fixe, avant tout paiement
3. **Tu valides, puis paiement** — USDT (BEP20) ou PayPal sur demande
4. **Je livre** — code final + explication ; tu m'envoies ton hash de transaction (tx), je confirme la réception et j'assure le support correctif de la livraison

## 📌 Travaux vérifiés sélectionnés

Chaque solution ci-dessous est publiée avec son **test exécuté avant publication** (code + test + résultat dans le Gist) :

- [`Buffer.concat` / `Buffer.copy` produisent des résultats invalides en silence](https://gist.github.com/digitopia376-sketch/960159ba37fbde8271001da3d42ebe4b) — `safeConcat` avec garde-fous
- [`pipeline` appelle `end` deux fois](https://gist.github.com/digitopia376-sketch/2aae75879c72955a324565484488a098) — `SafeWritable` idempotent
- [Deadlock à l'arrêt du processus](https://gist.github.com/digitopia376-sketch/a929bc496366b03d11283bf42fc4e5c7) — `GracefulTracker`, extinction propre et bornée
- [`fs.rm` incohérent avec `force` sous Windows](https://gist.github.com/digitopia376-sketch/c70cf5bf61406ffa292b3331e1f110c7) — wrapper `safeRm` prévisible
- [`--enable-source-maps` trop lent sur les gros fichiers](https://gist.github.com/digitopia376-sketch/7004805ecffc08c1f9782e009f2ac2db) — cache de sourcemaps
- [`Writer` incapable de traiter un `ArrayBuffer`](https://gist.github.com/digitopia376-sketch/5b3672924005561d4a8fe1dfb524af8f) — conversion sûre avant écriture



## 💳 Paiement

### USDT (BEP20 / BSC)

```
0x9e4b905E81B088C379b08596543B7f9c688f50a0
```

> ⚠️ Réseau **BEP20 uniquement**. Après l'envoi, transmets-moi ton hash de transaction : je confirme la réception avant de démarrer.

**PayPal** : disponible sur demande (envoie-moi un message avant l'envoi).

## 📬 Me contacter

Ouvre une **demande** via le [formulaire client](https://github.com/digitopia376-sketch/digitopia376-sketch/issues/new?template=client-request.yml) (problème, repro, budget, paiement) ou une issue libre sur ce profil — je réponds personnellement, en **français ou en anglais**, avec un premier avis gratuit.

---

<p align="center"><i>⚙️ En ce moment : je construis des outils d'automatisation pour développeurs (scan d'issues, génération de solutions, publication automatisée) — la rigueur d'un senior, la vitesse d'un script.</i></p>
