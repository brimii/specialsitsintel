# CLAUDE.md — Mémoire de projet : SpecialSitsIntel

> Ce fichier est lu automatiquement par Claude Code à chaque session.
> Il décrit le produit, la stack, les règles et la méthode de travail.
> **Tiens-le à jour** : à la fin de chaque phase, mets à jour la section « État d'avancement ».

-----

## 0. v2 REBUILD — état courant (2026-11-12)

**Le pipeline Claude de discovery est mort.** On repart from scratch avec un workflow manuel + un seul appel Claude par deal pour générer un commentary. L'historique Phases 1-5 ci-dessous décrit l'architecture précédente et reste en archive mais **ne pas l'exécuter** — le code correspondant est supprimé.

### Nouveau workflow (actif)

1. **Entrée manuelle** via `/admin/deals/new`. Form single-page avec sections repliables :
   - Identity (category, sub_type, target name+ticker+exchange, counterparty, status, min_tier)
   - Pricing (undisturbed / current / offer / tx value / currency / closing probability)
   - Dates (announce / HSR / 2nd request / verdict / expected close / hard deadline)
   - Narrative (short_desc + AI commentary avec bouton **"Generate with Claude"**)
   - Regulatory (regulators, phase, key risks)
   - Timeline (events {date, event_type, summary} — dérive automatiquement les Upcoming Catalysts)
   - Provenance (source_url + feed + accession — admin-only, jamais exposé client)

2. **Génération commentary** : click explicite sur le bouton → 1 appel Claude Sonnet (~$0.002/call) → texte retourné dans le textarea → admin review/edit/discard → Save écrit la valeur approuvée dans Supabase avec `ai_commentary_model` + `ai_commentary_at`.

3. **Édition** via `/admin/deals/[id]` même form, trigger `log_deal_change()` log chaque field change dans `deal_updates` (audit trail).

4. **Prix de marché** continue de se refresher via le cron Yahoo/Finnhub/Twelve Data (gratuit) → écrit `current_price` + `current_price_at`.

5. **Catalysts** : plus de table séparée. Dérivés en temps réel de `deal.timeline[]` filtré sur `date >= today`.

6. **Alerts** : static daily pour l'instant (`ALERTS` dans `app/data/content.ts`). Real-time plus tard si besoin.

### Critères de sélection des deals (décision user 2026-12-03)

- **Cible** cotée sur une bourse US (NYSE / Nasdaq / NYSE American), deal toujours en cours, annoncé en 2026.
- **Acquéreur coté** (n'importe quelle bourse), market cap ≥ **1 Md$**. Exclus : PE / privés / SPAC / cibles OTC.
- **Cas limite** (acquéreur proche ou sous le seuil) : OK **uniquement si le deal est tradable sur les marchés** (cible ET acquéreur cotés). Cette règle de tradabilité vaut pour tous les deals, même les gros.
- **Aucun champ vide sur le site** : chaque deal doit avoir prix, offre, undisturbed, valeur, régulateurs, phase, proba de close, commentaire, timeline… Ce qui n'est pas trouvable est listé pour revue humaine (garder / enlever).
- **Accès ouvert pendant le dev** : `OPEN_ACCESS` (défaut = ouvert) → tout visiteur voit tous les deals sans login. Mettre `OPEN_ACCESS=false` dans Vercel pour rétablir le gating par palier avant la commercialisation.

### Ce qui est SUPPRIMÉ

- **Code pipeline discovery** : `lib/pipeline.ts`, `lib/discovery.ts`, `lib/discovery-eu.ts`, `lib/discovery-apac.ts`, `lib/enrich.ts`, `lib/pdf.ts`
- **Sources feeds** : `lib/sources/sec-edgar.ts`, `lib/sources/cma.ts`, `lib/sources/dg-comp.ts`, `lib/sources/tdnet.ts`, `lib/sources/hkex.ts`, `lib/sources/asx.ts`, `lib/sources/sgx.ts`, `lib/sources/press-release.ts`
- **Cron automation discovery** : `app/api/cron/run` (`vercel.json` crons table réduite à `refresh-prices` seule)
- **Review queue** : `app/admin/review/` + table `review_queue` dans Supabase
- **Seeded array** : `app/data/deals.ts` DEALS = `[]` (était 178 deals en fallback, maintenant vide)
- **Scripts** : `scripts/seed-deals.ts`
- **Alerts live blend** : `lib/alerts.ts` (lisait les `_auto_publish` du pipeline)

### Ce qui est CONSERVÉ

- Market data refresh : `lib/sources/market-data.ts` + cron `refresh-prices` (free, utile pour `current_price`)
- Admin pages overview + users + deals form
- Stripe (checkout, portal, webhook — intacts)
- Auth Supabase (SSR cookies, confirmation email, reset password)
- Tous les composants publics (DealTable, DealDetail, PriceChart, Ticker, KpiBar, Catalysts, AlertStrip, Historical, Market Regime, etc.)
- Historical page (Hall of Fame, HIST array statique — c'est éditorial, pas live data)

### Nouveau schéma Supabase

Voir `supabase/migrations/0005_rebuild_deals.sql`. Les colonnes clés :

- Identity : `category`, `sub_type`, `target_name`, `target_ticker`, `target_exchange`, `target_country`, `counterparty_name`, `counterparty_ticker`
- Pricing : `undisturbed_price`, `current_price`, `offer_total_per_share` + break-down (cash/stock/exchange_ratio/cvr), `transaction_value_usd`, `currency`
- Dates : `announce_date`, `hsr_filing_date`, `second_request_date`, `verdict_date`, `expected_close`, `hard_deadline`
- Regulatory : `primary_regulators[]`, `regulatory_phase`, `key_risks[]`
- Narrative : `status`, `short_desc`, `ai_commentary`, `ai_commentary_at`, `ai_commentary_model`, `closing_probability`
- JSONB bags : `timeline[]`, `category_data`
- Provenance (ADMIN ONLY) : `source_url`, `source_feed`, `source_accession`

**Spread et days-to-close sont DÉRIVÉS** à la demande (`annualisedSpread()`, `daysToClose()` dans `app/data/schema.ts`), pas stockés — sinon ils désynchronisent dès que `current_price` bouge.

### Data sources approuvées (macro / market / news — PAS discovery)

Pour la Market Regime page et les widgets macro (BLS indicators, news feed, etc.) — fetchers à construire plus tard :

- **BLS** (bls.gov) : CPI, employment, PPI — données officielles US
- **OANDA** : FX rates (si besoin pour deals multi-currency)
- **Kitco** : spot metals
- **CoinGecko** : crypto
- **Trading Economics** : macro global
- **Investing.com** : backup universal
- **Reuters** : news feed pour alerts

Ces sources NE servent PAS à peupler la table deals (c'est manuel). Elles servent uniquement à enrichir le contexte macro + le ticker + les alerts.

-----

## 1. Le produit

**SpecialSitsIntel** est un terminal d’intelligence *event-driven* / *special situations* destiné aux fonds d’investissement institutionnels. Il suit en temps réel des situations spéciales (merger arbitrage, activisme actionnarial, dette distressed, spin-offs, restructurations, tender offers) avec scoring IA, suivi réglementaire multi-juridictions, prédiction de calendrier et analytics de portefeuille.

**Positionnement** : « Tout ce que Bloomberg ne fait pas, à une fraction du coût. » Concurrents directs : Reorg / Octus. Notre différenciation repose sur la vitesse de l’IA combinée à une vérification humaine rigoureuse des données.

**Public** : analystes et gérants de fonds event-driven. Accès institutionnel, données fiables et sourcées.

**Point de départ technique** : une maquette existante en un seul fichier HTML (`specialsitsintel_premium_2.html`) avec 8 pages — Home, Deal Universe, My Portfolio, Strategies, Market Regime, Historical, Regulators, Glossary — et 3 modales (Request Access, Contact Sales, Log in). Cette maquette définit le design de référence à conserver fidèlement.

-----

## 2. La règle d’or (NON NÉGOCIABLE)

> **On ne fait JAMAIS confiance au navigateur.**
> Toute décision d’accès — qui voit quel contenu selon son abonnement — se prend **côté serveur** (API routes + Row Level Security dans Postgres).
> Cacher du contenu en CSS ou en JavaScript ne protège rien : n’importe qui peut ouvrir les outils développeur et tout lire.
> **Si une donnée arrive dans le navigateur, considère-la comme publique.**

Corollaires appliqués partout :

- Le filtrage des deals et de leurs champs selon le palier se fait **avant** l’envoi au navigateur.
- Le palier (`tier`) d’un utilisateur n’est mis à jour **que** par le webhook Stripe vérifié côté serveur — jamais depuis le front.
- Toute API route sensible revérifie l’identité et le rôle de l’appelant.

-----

## 2 bis. Règle produit (positionnement)

> **Ne JAMAIS exposer aux clients les URLs source brutes** (SEC EDGAR filings, gov.uk CMA case pages, DG COMP cases, TDnet PDFs, HKEX disclosures, ASX announcements).

Le produit se vend comme un **terminal d'intelligence event-driven curé par IA + validation humaine**, pas comme un agrégateur de liens. Exposer les URLs sources :

- révèle que les données viennent de feeds publics gratuits → commoditise le produit ;
- permet à un client de paster l'URL dans son propre scraper et de reproduire le service à coût quasi nul ;
- mine la perception "premium" du terminal vs Bloomberg / Reorg / Octus.

**Ce qui reste OK côté UI client** :
- Le label de la source (badge "SEC" / "CMA" / "DG COMP" / "TDnet" / "HKEX" / "ASX") — montre la breadth de couverture sans donner le lien.
- Le drapeau et le régulateur (`FTC`, `DOJ`, `DG COMP`...) — métadonnée standard du marché.
- Les dates, valeurs, commentaire IA, scoring — c'est la valeur curée qu'on vend.

**Ce qui doit rester côté admin uniquement** :
- `deal_updates.source_url` (la vraie URL du filing).
- Les boutons Discover / Enrich / Approve / Reject / Backfill.
- Les logs de discovery.

Le `/admin/review` peut montrer les URLs (c'est le panneau admin). Le `/` public ne doit JAMAIS rendre `source_url` cliquable, ni le sérialiser dans le HTML du browser.

-----

## 3. La stack

|Couche                   |Outil                                              |Rôle                                           |
|-------------------------|---------------------------------------------------|-----------------------------------------------|
|App + hébergement        |**Next.js** (App Router, TypeScript) sur **Vercel**|Front + API routes, déploiement par `git push` |
|Base + comptes + sécurité|**Supabase** (PostgreSQL + Auth + RLS)             |Données, authentification, sécurité par ligne  |
|Paiements / abonnements  |**Stripe** (Checkout + webhooks + Customer Portal) |Souscriptions récurrentes, facturation         |
|Pipeline de données      |**Claude API** (gamme Sonnet) + **Vercel Cron**    |Extraction structurée de l’actualité financière|

Ne pas introduire de nouvelle bibliothèque lourde, de nouveau framework ou de nouvelle palette sans raison explicite. Rester dans cette pile.

-----

## 4. Les paliers d’abonnement

|Palier (`tier`)|Prix                   |Accès                                                                      |
|---------------|-----------------------|---------------------------------------------------------------------------|
|`free`         |0 €                    |5 deals max, spread + proba de close. Pas de commentaire IA ni scoring FTC.|
|`analyst`      |150 €/mois (1 800 €/an)|Tous les deals + scoring IA + NLP FTC + charts + tracker portefeuille.     |
|`institutional`|600 €/mois             |Tout Analyst + API + multi-seat (3) + optimiseur Kelly.                    |
|`enterprise`   |2 500 €/mois           |Tout + white-label + seats illimités + intégrations custom.                |

Hiérarchie d’accès : `free` < `analyst` < `institutional` < `enterprise`. Un utilisateur voit un deal si son `tier` ≥ `min_tier` du deal.

-----

## 5. Schéma de base de données (référence)

Six tables. RLS activée sur **toutes**. Voir le guide pour le SQL complet ; rappel des structures :

- **`profiles`** — `id` (= auth.users), `email`, `nom`, `fund`, `aum`, `tier` (défaut `free`), `role` (défaut `user`, ou `admin`), `created_at`. Un trigger crée automatiquement une ligne à chaque inscription.
- **`subscriptions`** — `user_id`, `stripe_customer_id`, `stripe_subscription_id`, `tier`, `status` (`active`/`past_due`/`canceled`), `current_period_end`.
- **`deals`** — `nom`, `acquereur`, `valeur`, `spread`, `proba_close`, `ev`, `regulateur`, `categorie`, `statut`, `region`, `description`, `ai_commentary`, `min_tier` (défaut `analyst`), `updated_at`.
- **`deal_updates`** — audit trail : `deal_id`, `champ_modifie`, `ancienne_valeur`, `nouvelle_valeur`, `source_url`, `confiance` (0–100), `auteur` (`ia`/`humain`), `created_at`.
- **`sources`** — `nom`, `type` (`sec`/`regulateur`/`news`), `url`, `derniere_verif`.
- **`review_queue`** — `proposition` (jsonb), `source_url`, `confiance`, `statut` (`en_attente`/`approuve`/`rejete`), `created_at`.

-----

## 6. Conventions de code

- **Langue** : tout en anglais (code, commentaires, UI). Produit destiné à un public institutionnel international. Les anciens commentaires en français peuvent rester ; le nouveau code utilise l'anglais.
- **TypeScript** partout, typage explicite des données venant de la base.
- **Composants React** clairs et découpés : `Sidebar`, `KpiBar`, `Ticker`, `DealTable`, `DealDetail`, pages, modales.
- **Données** lues via des **API routes côté serveur**, jamais en exposant la base directement au navigateur pour le contenu restreint.
- **Client Supabase** : bien distinguer le client navigateur (clé `anon`) du client serveur (sessions par cookies ; clé `service_role` strictement serveur).
- **Design** : conserver fidèlement la palette, les polices (DM Mono, Syne, Instrument Serif), les espacements et l’esthétique « terminal » de la maquette.
- **Git** : commits fréquents, messages clairs, après chaque étape qui fonctionne.

-----

## 7. Sécurité (rappels permanents)

- **Aucun secret dans le code.** Clés Stripe, `service_role` Supabase, clé Anthropic → variables d’environnement (`.env.local` en dev, Environment Variables sur Vercel).
- `.env.local` et `node_modules` doivent être dans `.gitignore`. Aucun secret dans l’historique git.
- Une variable préfixée `NEXT_PUBLIC_` est **exposée au navigateur** → n’y mettre jamais un secret. Seule la clé Supabase `anon` (publique, protégée par RLS) peut l’être.
- Webhook Stripe : **vérifier la signature** + traitement **idempotent**.
- Valider toutes les entrées **côté serveur**, ne jamais faire confiance au front.
- Tester les paiements en **mode test** Stripe (cartes fictives) avant tout passage en réel.

-----

## 8. Le pipeline de données (Phase 3) — principes

- **Les sources priment sur l’IA.** L’IA lit des sources, elle ne « sait » rien. Sources publiques uniquement : SEC EDGAR (gratuit), flux RSS des régulateurs (FTC, DOJ, DG COMP, CMA…), communiqués officiels. **Jamais de republication de données sous licence** (Bloomberg, Reuters, Reorg).
- **Validation humaine obligatoire** pour tout changement de statut matériel (closing, blocage, échec). L’IA propose → file `review_queue` → l’humain valide.
- **Garde-fous** : un changement va en `review_queue` si `type_changement` est MAJEUR, OU `confiance` < 85, OU une seule source. Sinon (mineur, haute confiance, sources concordantes) → écriture + trace dans `deal_updates`.
- **Traçabilité** : chaque donnée porte sa `source_url`, son horodatage et son score de confiance. Historique conservé dans `deal_updates`.
- En finance, une donnée fausse est une faute réputationnelle grave. **Ne jamais privilégier la rapidité sur la justesse.**

-----

## 9. Méthode de travail attendue

- **Une phase / un objectif à la fois.** Ne pas anticiper les phases suivantes.
- **Expliquer avant de coder** : pour toute tâche non triviale, décrire le plan/flux en quelques lignes, attendre validation, puis coder par étapes vérifiables.
- **Montrer avant d’enregistrer** les fichiers de configuration sensibles (SQL, env, webhooks).
- Après chaque étape qui marche : proposer un **commit** et signaler s’il faut mettre à jour ce `CLAUDE.md`.
- En cas d’erreur : demander l’erreur brute complète, donner la cause probable en langage simple, la correction minimale, et comment vérifier.
- **À CHAQUE début de session côté humain — RÈGLE SUPERSÉDÉE le 2026-10-23** : plus de dev local. Le projet tourne 100% cloud (Vercel prod + Vercel preview URLs + Supabase + Stripe live). Workflow dev : https://claude.ai/code → cloud session → PR → preview URL Vercel pour test. Zéro Node sur le poste humain, zéro `.env.local` à maintenir. Les secrets vivent dans Vercel Environment Variables + Supabase dashboard + Stripe dashboard. Runbook complet : `docs/DEPLOY.md`. Health check en prod : `GET /api/health?key=<CRON_SECRET>`.
- **Backfill historique (Phase 5) = à faire À LA TOUTE FIN.** Tant que des features live / UX ne sont pas finalisées, ne JAMAIS proposer le backfill DG COMP / SEC EDGAR comme prochaine étape principale. Le scaffold est ready (bouton 📚 dans `/admin/review`) — on attend la consigne explicite "on attaque le backfill" avant de lancer.

-----

## 10. Feuille de route (phases)

- **Phase 0 — Socle** : recréer la maquette en composants Next.js ; créer les 6 tables ; migrer les deals du HTML vers la base ; brancher la page Universe sur Supabase.
- **Phase 1 — MVP commercial** : Auth Supabase (inscription/connexion/lien magique) ; Stripe Checkout + webhook ; restriction par palier (RLS + filtrage API).
- **Phase 2 — Gestion** : exploiter les dashboards Supabase + Stripe ; page `/admin` (rôle admin) si besoin.
- **Phase 3 — Pipeline semi-automatique** : Cron + SEC EDGAR + extraction Claude API + `review_queue` + garde-fous.
- **Phase 4 — Automatisation étendue** : publier seuls les changements mineurs à haute confiance ; l’humain garde le matériel.
- **Phase 5 — Backfill historique** : peupler la base avec les deals event-driven passés à partir des sources déjà branchées. Ordre d'attaque prévu (selon rendement décroissant) :
  1. **DG COMP 1990-aujourd'hui** — le JSON Open Data déjà consommé contient **10,232 cases historiques** (~6-8k deals exploitables après dédup). Aucune nouvelle source à brancher, juste retirer le filtre `daysBack` et batcher en plusieurs nuits.
  2. **SEC EDGAR 2001-aujourd'hui** — full-text search remonte à 2001 (S-4 / DEFM14A / SC TO-T / SC 13D / 13E-3 / 8-K). Estimé ~12-20k filings → ~6-10k deals uniques. 2-3 nuits de batch.
  3. **HKEX / ASX / SGX en temps réel** — finir la couverture APAC live AVANT d'attaquer leur historique (déjà difficile car archives plus courtes).
  4. **CMA 2014-aujourd'hui** + archives Competition Commission pré-2014 via webarchive.nationalarchives.gov.uk si on creuse. Estimé ~600-800 cas récents + ~400 pré-2014.
  - **TDnet** : l'archive quotidienne ne remonte qu'à 2-3 ans en URL pattern actuel ; au-delà il faut TDnet Premium (payant) — peu rentable pour le moment.
  - **Coût Claude API estimé** : ~75-150 USD pour ~15-20k extractions avec prompt caching (50 req/min Tier 1 → ~5-7h cumulées de batch nocturne).
  - **Avantage qualité** : les deals passés ont leur outcome connu → on enrichit automatiquement (`statut="Closed"`, `proba_close=100`, `spread=0`) → moins d'hallucinations possibles.

-----

## 11. État d’avancement

> Mets à jour cette section au fil du projet pour que les futures sessions sachent où on en est.

- [x] Phase 0 — Socle (migration vers Next.js + base) ✅
- [x] Phase 1 — Auth + Stripe + restriction par palier ✅
- [x] Phase 2 — Gestion / admin ✅
- [x] Phase 3 — Pipeline de données semi-automatique ✅ (US/EU/APAC live + 2nd-pass PDF enrichment + 3rd-pass press-release enrichment)
- [ ] Phase 4 — Automatisation étendue (publication auto des changements mineurs)
- [ ] Phase 5 — Backfill historique (voir feuille de route)

---

**Session 2026-08-20 — Twelve Data cascade + 3rd-pass press-release finder (PRN/BW/RNS/EDINET)** :

- ✅ **Twelve Data ceiling atteint à 93.7%** (`lib/sources/market-data.ts`) :
  - Cascade `toTwelveDataSymbolCandidates(ticker, exchange)` → renvoie 3 formats à essayer par ticker : MIC (`XTKS`), Yahoo suffix (`.T`), naked. `fetchTwelveDataBatch` boucle sur les candidats jusqu'au 1er quote valide.
  - **Throttling 7.6s** entre chaque call (free tier = 8 req/min). Abort du batch au 1er 429. `bumpUsage` skip sur 429 (les rate-limits ne consomment pas de quota).
  - **Verdict final** : les 10 tickers unresolved (5 TSE modernes 5-char alphanumérique post-2024 : `217A0` `8190` `14450` `136A0` `6225` ; 2 US délistés post-M&A : `XTND` `ALGR` ; 2 ASX délistés : `HHR` `HCD`) ne sont **dans aucun free provider**. TD retourne des 404 propres sur les 3 formats. Coverage plafond structurel = **148/158 = 93.7%** des deals avec ticker.

- ✅ **3rd-pass press-release finder** (`lib/sources/press-release.ts` + extension `lib/enrich.ts`) — nouvelle passe d'enrichissement après la 2e passe PDF, quand `v = TBD` OU `pr.o = 0` :
  - **4 sources en parallèle** via `Promise.allSettled` : PR Newswire, Business Wire, LSE RNS (via Investegate.co.uk), EDINET.
  - **Timeout 8s par source**, first non-null match wins, priorité PRN > BW > RNS > EDINET.
  - `enrichDealFromPressRelease(deal)` chaîne finder → réutilise `ENRICH_SYSTEM_PROMPT` de la 2e passe (aucun nouveau prompt).
  - **Câblage live** dans les 3 pipelines discovery (`discovery.ts`, `discovery-eu.ts`, `discovery-apac.ts`) — logs `PR-ENRICHED SOURCE :: nm :: before → after`.
  - **Nouveau bouton admin** `📰 Enrich from press releases` dans QUEUE MAINTENANCE (`app/admin/review/actions.ts` :: `enrichFromPressReleases`) — rétro-actif sur queue + deals approuvés, audit row `_enrich_press`.
  - **Diagnostics** : `resetPrStats()` + `logPrStats()` + `sampleOnce()` per source pour identifier rapidement quel endpoint est cassé sans polluer les logs.

- 📊 **Résultat honnête après 3 itérations de fix** :

| Source | Status final | Diagnostic |
|--------|--------------|------------|
| **PRN** | 165/165 réponses, 4/165 matches | Endpoint OK, mais faible pour notre mix de deals (PRN = US-centric, nos deals US arrivent déjà complets via SEC) |
| **BW** | 403 sur tous — WAF TLS-fingerprint | Pas fixable sans vrai browser (Playwright), pas juste des headers |
| **RNS** | Endpoint OK (Investegate), matches ≈ 0 | Nos deals UK arrivent déjà complets via CMA |
| **EDINET** | Skipped propre — nécessite `EDINET_API_KEY` | Register gratuit sur https://disclosure2.edinet-fsa.go.jp/weee0020.aspx pour l'activer |

- 🎯 **Plafond structurel** : PRN/BW/RNS = wires occidentaux ⇒ couvrent US/UK, redondant avec nos sources filings existantes. Notre vrai gap (~45 deals HKEX/ASX/TDnet sans prix) est **peu couvert par ces 4 wires**. Les vrais wires APAC (Nikkei, Kyodo, SCMP, AAStocks) sont payants.

- ✅ **DealDetail markup polish** (early in session) : nouveau bloc price mono top-left (`CURRENT $X.XX  →  OFFER $Y.YY`) sourcé de `pr.c` et `pr.o`, avec fallback `—` si absent. `runMarketPriceRefresh` écrit maintenant `pr.c` (current) au lieu de `pr.u` (undisturbed) — semantic fix critique + seed `pr.u = pr.c` si `pr.u = 0` pour que PriceChart ait un baseline à afficher.

**Commits de la session (8 total) :**
- `f1938fc` — Twelve Data cascade MIC → Yahoo suffix → naked
- `c4d227c` — Twelve Data throttle 7.6s + abort on 429 + no bump on rate limit
- `fef8c12` — Enrich 3rd-pass press-release finder (PRN + BW + RNS + EDINET)
- `0a0e350` — Press-release per-source sample-log + aggregate stats
- `a077df4` — Press-release 4 targeted fixes (PRN bodyMatches / BW URL / RNS Investegate / EDINET api key)
- `1622a94` — Press-release fix RNS regex → /Article.aspx not /announcement

**⚠️ Décisions figées côté user** :
- **EDINET → PAS de registration** pour l'instant (barrière d'inscription). Reste flagué "à améliorer" — si un jour on veut vraiment fermer le gap APAC, register + pousser l'intégration jusqu'à télécharger le ZIP XBRL/PDF (`api.edinet-fsa.go.jp/api/v2/documents/{docID}?type=1`).
- **PRN / BW / RNS gardés en l'état** — le rendement est modeste mais le coût est faible (4 calls parallèles avec timeout 8s). À améliorer plus tard : query optimisation, BW alternative sans WAF, RNS matching plus permissif.

3. **Phase 4 — publication auto MINEUR** :
   - Toute update dont `type_changement = MINEUR` ET `confiance >= 90` ET ≥2 sources concordantes → publie directement (skip `review_queue`)
   - Ajouter un compteur au funnel discovery : `autoApproved` vs `queued`
   - Log audit row `_auto_publish` dans `deal_updates`
   - Le humain garde la validation manuelle sur MAJEUR uniquement

4. **Prépa production** — Stripe live + Vercel deploy + tests E2E (voir CLAUDE.md section 10 phase suivante).

5. **Backfill historique** — TOUT À LA FIN comme convenu (règle section 9).

**Branche en cours** : `claude/create-claude-md-memory-o4d1u`. Dernier commit (`1622a94`) = "Press-release: fix RNS regex — Investegate uses /Article.aspx not /announcement".

**Session 2026-06-15 — DealDetail polish + prompt 1ère passe APAC + purge seeded + LIVE date auto + market data infra** :

- ✅ **DealDetail panel** (`app/components/DealDetail.tsx`) — badge source à côté du nom, sub-line mono `ticker · announced MMM YYYY`, badge source aussi dans la section Regulatory. Sans exposer d'URL (règle 2 bis respectée).

- ✅ **Prompt 1ère passe APAC durci** (`lib/discovery-apac.ts`) — nouvelle section `Self-disclosure filter (CRITICAL)` qui coupe dès la 1ère passe : `nm == acq` (self-deal), 自己株式取得 (buyback), 大量買付行為への対応方針 (buyout defense), 連結子会社間の合併 (intra-group reorg), HKEX AGM circulars / IFA appointments, ASX substantial-holder notices des passive funds (BlackRock/Vanguard/State Street/MUFG/GPIF/etc.). Interdiction explicite de `N/A` — toujours `TBD`.

- ✅ **Purge des 213 seeded** (côté humain via SQL Editor) — user a supprimé toutes les fixtures d'origine, gardé uniquement les deals traçables via `deal_updates._creation`. Base propre : ~113 deals, tous sourcés par le pipeline. Backup CSV export fait avant.

- ✅ **LIVE date auto** (`app/components/Sidebar.tsx`) — le pill LIVE affiche `Jun 15, 2026` (`toLocaleDateString en-US`), refresh auto au midnight suivant via setTimeout, `suppressHydrationWarning` sur le span pour éviter mismatch SSR/CSR.

- ✅ **MARKET DATA INFRA — le gros morceau** (`lib/sources/market-data.ts` + `supabase/migrations/0004_market_prices.sql` + cron + bouton admin) :
  - **Migration SQL 0004** : tables `market_prices` (cache TTL 15min) + `api_usage` (compteur quotidien par provider). Le user doit la coller dans SQL Editor Supabase pour activer.
  - **Waterfall 4 providers** : Yahoo → Finnhub (US) → Twelve Data → Alpha Vantage. Route par géo (US/LSE/APAC/XETRA/EURONEXT/TSX). Fallback progressif.
  - **Yahoo endpoint `/v8/finance/chart/{symbol}`** (le `/v7/finance/quote` batch demande crumb+cookie depuis 2024). Per-symbol mais parallélisé Promise.all en vagues de 15 → 150 tickers en ~2-4s.
  - **Symbol normalisation robuste** : HKEX pad à 4 digits (`00513 → 0513.HK`, pas `513.HK`), Shanghai `.SS` pour codes 6-digits commençant par 6, Shenzhen `.SZ` pour 0/3, split composite tickers `"CRBG / EQH" → "CRBG"`.
  - **3 passes de retry Yahoo** : (1) suffixé normal, (2) naked ticker pour catch US mis-classifiés (MKC/GETY/PLD/LEG), (3) `.L` LSE pour EURONEXT-guessed qui échouent (Schroders SDR).
  - **Cache 15 min** : divise l'usage par 10-50× ; 122 hits sur re-run = 0 call.
  - **Compteur quotidien hard-stop à 90%** : `api_usage(provider, day, count)`. Twelve Data 800/j → stop à 720. Alpha Vantage 25/j → stop à 22.
  - **Tiering T1/T2/T3** : Hot = spread>0 + Closing/Litigation, Active = Review/Phase II/etc., Cold = Closed/Blocked/Dead (skip). En pratique, T3 skip ~15 deals/run.
  - **Server action `refreshMarketPricesNow`** (admin-gated) + bouton **📊 Refresh market prices** dans QUEUE MAINTENANCE. Résultat live : **137/148 = 93% coverage** en 7s.
  - **Cron Vercel** : nouveau `/api/cron/refresh-prices` (Bearer CRON_SECRET), scheduled `0 22 * * *` (22:00 UTC = post-close NYSE). Vercel Hobby limite à 2 crons daily → on est au max. Sur Pro tu peux passer hourly.

- ⚠️ **11 tickers restent unresolved** (`unresolved=11 rows by exchange:`) après tous les fix Yahoo :
  - **TSE (5)** : `217A0, 136A0, 14450, 6225, 8190` — codes modernes 5-alphanumériques Tokyo (2024+), Yahoo n'a pas encore. Twelve Data si.
  - **US (2 uniques)** : `XTND, ALGR` — probablement délistés post-M&A.
  - **ASX (2)** : `HHR, HCD` — délistés ou tickers incorrects.
  - **EURONEXT (0 après fix LSE)** : SDR maintenant résolu via `.L` retry.

- 🔑 **À faire par le user demain** :
  - **(obligatoire)** Coller `supabase/migrations/0004_market_prices.sql` dans SQL Editor Supabase.
  - **(recommandé)** Register sur https://twelvedata.com/register (gratuit, 800/j) + ajouter `TWELVEDATA_API_KEY=xxx` dans `.env.local` → catch les ~7-8 tickers TSE modernes restants (93% → ~97% coverage).
  - **(optionnel)** Idem pour https://finnhub.io/register (US real-time free) et https://www.alphavantage.co/support/#api-key (25/j historical only).

**Commits de la session (10 total) :**
- `1866dc6` — DealDetail polish + APAC 1st-pass prompt hardening
- `ef10bcb` — Sidebar: live date auto-updates
- `59e46f2` — Market data infra (cache + waterfall + tiering + cron)
- `3294a0b` — Yahoo /v8/chart endpoint (crumb bypass)
- `2d915ef` — Unresolved tickers diagnostic log
- `60aedc4` — Symbol normalisation + naked-ticker retry
- `917b7a9` — LSE retry pass + dedup unresolved log
- (+ SQL delete de 200+ seeded deals côté SQL Editor, non versionné)

**Résultats concrets côté prod locale :**
- Base propre : **113 deals** tous sourcés, plus aucun "Seeded"
- Market prices : **137 deals ont maintenant un `pr.u` réel** (spreads / EV corrects sur `/`)
- Cache TTL 15 min protège les quotas
- LIVE pill affiche la vraie date du jour

**⚠️ Bug UX découvert en fin de session (le user l'a remarqué) — 3 fixes courts à faire EN PRIORITÉ demain :**

- **`pr.u` (prix marché) n'est affiché nulle part** dans l'UI. On le fetch (138/148 deals ont un vrai `pr.u`), on l'écrit en base, mais aucun composant ne le rend visible. Il n'est utilisé qu'en interne pour le calcul du spread + le chart. → Ajouter un cell "Current Px" (mono, format `$X.XX`) dans la KPI mini grid de `DealDetail.tsx` — c'est là que ça a du sens (side panel quand on click un deal). Optionnellement une colonne "Px" dans `DealTable.tsx` (mais risque de charger visuellement le tableau — à voir).
- **`pr.c` (prix close) n'est jamais peuplé**. Yahoo `/v8/finance/chart` retourne `chartPreviousClose` et `previousClose` dans le meta — les ajouter dans `fetchYahooOne()` + les persister dans market_prices (ajouter colonne `price_prev` si besoin) + les propager dans `deal.price.c` via `runMarketPriceRefresh`. Sans ça le PriceChart est plat (le seed déterministe multiplie `pr.c` mais si `c=0`, tout retombe à 0).
- **Chart plat sur les nouveaux deals** — conséquence directe des 2 points ci-dessus. Une fois `pr.c` peuplé le chart devrait s'afficher normalement. Fallback défensif dans `PriceChart.tsx` : si `pr.c === 0`, utiliser `pr.u` comme approximation.

**À faire à la prochaine session (ordre suggéré) :**
1. **Coller la migration `0004_market_prices.sql` dans SQL Editor Supabase** (obligatoire pour le cache + api_usage).
2. **Fixer les 3 bugs UX ci-dessus** (~15-20 min) — sans ça la valeur ajoutée du refresh market prices est invisible pour l'utilisateur final.
3. **Setup Twelve Data + Finnhub** (5-10 min côté user, env vars) → push la coverage à ~97% (catch les 5 TSE modernes + tickers délistés).
4. **Sources deal price** — PR Newswire / Business Wire / RNS / SEDAR+ / AMF / BaFin / EDINET pour compléter `v` et `pr.o` sur les nouveaux deals (~2-3h de code, gratuit, gros gain sur les 45 `skippedNoTicker`).
5. **Phase 4** — auto-publication des changements MINEUR à haute confiance.
6. **Prépa production** — Stripe live + Vercel deploy + tests E2E.
7. **Backfill historique** — TOUT À LA FIN.

**Branche en cours** : `claude/create-claude-md-memory-o4d1u`. Dernier commit (`cd1880b`) = "CLAUDE.md: snapshot session 2026-06-15 (market data infra + LIVE date + purge seeded)".

---

**Session 2026-06-14 — Source badges + filtre source + fixes qualité enrich + règle produit "ne pas exposer les URLs"** :

- ✅ **Per-deal source badge** dans `DealTable` (`app/data/deals.ts` + `lib/deals.ts` + `app/components/DealTable.tsx`) — petite pastille colorée à côté du nom du deal qui indique d'où il vient. Couleurs : SEC=cobalt, CMA=crimson, DG COMP=navy, TDnet=amber, HKEX=violet, ASX=cobalt. Bucketage via URL pattern depuis `deal_updates._creation` (cohérent avec le dashboard `/admin`).

- ✅ **Heuristique source pour les 213 seeded** (`deriveSourceFromDeal()` dans `app/data/deals.ts`) — pour ne plus afficher "Seeded" gris sur les fixtures d'origine, on dérive la source du drapeau :
  - 🇺🇸 / 🇨🇦 / 🇮🇳 / 🇸🇦 → SEC (ADR-filers)
  - 🇬🇧 → CMA
  - 🇩🇪 / 🇫🇷 / 🇸🇪 / 🇨🇭 / autres EU continentaux → DG COMP
  - 🇯🇵 → TDnet · 🇭🇰 / 🇨🇳 → HKEX · 🇦🇺 / 🇳🇿 → ASX
  - Fallback final sur `reg` (EU/APAC/US)
  - URL réelle wins toujours quand disponible (l'heuristique n'est qu'un fallback).

- ✅ **Filtre SOURCE dans la filter-bar de `/`** (`DealUniverse.tsx`) — nouvelle ligne de boutons après REGION : All / SEC / CMA / DG COMP / TDnet / HKEX / ASX. Chaque chip tinté avec la couleur de son badge. Click pour ne voir que les deals de cette source. Reset filters remet à All.

- ✅ **Fixes qualité dans la 2e passe enrich** (`lib/enrich.ts` + propagation) :
  - `isUselessName()` étendu : couvre maintenant N/A, na, not available, not disclosed, none, null, undisclosed, unknown acquirer.
  - Prompt enrich strictement renforcé : "placeholder is ALWAYS TBD, NEVER N/A / None / Null / Not Available / etc." + règle sur self-disclosures.
  - Nouveau helper `nmEqualsAcq()` : normalise les 2 noms (strip Inc/Corp/Ltd/Plc/Holdings/HD/Co + ponctuation) et détecte les faux positifs où la cible et l'acquéreur sont la même entité (typiquement un buyback / AGM circular / restructuring notice mal classé en M&A par la 1ère passe). Smoke-testé sur 8 cas (8/8 pass).
  - Check `SELF_NAME` câblé dans `discovery-apac.ts`, `discovery-eu.ts`, et `approveAllClean()` (compteur `skippedSelfName` au funnel).
  - Dedupe : 3 copies locales de `isUseless` dans `actions.ts` remplacées par le shared import.

- ✅ **Règle produit "ne pas exposer les URLs source" enregistrée** (section 2 bis de CLAUDE.md) — positionnement premium du terminal vs Bloomberg/Reorg/Octus. Le label source en badge reste OK (montre la breadth), mais jamais d'URL cliquable côté client. Le scope `source_url` reste admin-only.

**Commits de la session :**
- `5f94655` — DealTable: source badge next to deal name
- `e950f03` — Deals: derive source label from flag for seeded fixtures
- `00ad9ce` — DealUniverse: SOURCE filter row
- `05aa2dc` — Enrich: handle N/A placeholders + self-deal false positives
- + CLAUDE.md (cea7252 backfill rule, af32cbf session-start rule, a7bb5ff path)

**À faire à la prochaine session (ordre suggéré) :**
1. (Optionnel) Améliorer le DealDetail panel — sans exposer les URLs, mais en montrant peut-être un meilleur layout des infos source/regulator.
2. Refresh prompt 1ère passe pour TDnet — réduire les faux positifs où nm == acq dès la première extraction (économise un Claude call à la 2e passe).
3. SEC EDGAR backfill scaffold (même pattern que DG COMP, deferred avec le reste du backfill à la toute fin).
4. **Backfill historique** — reste programmé pour la TOUTE FIN (DG COMP d'abord, puis SEC EDGAR).

**Branche en cours** : `claude/create-claude-md-memory-o4d1u`. Dernier commit (05aa2dc) = "Enrich: handle N/A placeholders + self-deal false positives".

---

**Session 2026-05-31 — Couverture APAC live + 2e passe + colonne Size** (état à la coupure) :

- ✅ **APAC live = TDnet (Tokyo) + HKEX (Hong Kong)** branchés via `lib/discovery-apac.ts` (orchestrateur `Promise.allSettled`).
  - `lib/sources/tdnet.ts` : scrape les pages d'index quotidiennes `release.tdnet.info/inbs/I_list_001_YYYYMMDD.html` ; regex anchoré sur classes `kjCode`/`kjName`/`kjTitle` ; codes 5 caractères alphanumériques ; pré-filtre Japonais (TOB/MBO/公開買付/株式取得/合併/etc.).
  - `lib/sources/hkex.ts` : appelle le **servlet officiel** `https://www1.hkexnews.hk/search/titleSearchServlet.do` en GET (POST = 405) avec fenêtre `fromDate/toDate` → renvoie `{result: "<JSON array stringifié>"}` avec ~3900 disclosures par semaine ; parse + filtre catégorie HKEX (DISCLOSEABLE / MAJOR / VERY SUBSTANTIAL / SCHEME OF ARRANGEMENT / MANDATORY OFFER…) ; les anciennes URLs `/listedco/listconews/sehk/YYYY/MMDD/index_e.htm` sont TOUTES dépréciées (404).
  - Prompt système APAC enrichi : section dédiée HKEX (5-digit codes, SFC/HKEX/MOFCOM routing) + section Language CRITICAL qui force tout en anglais (translittération Romaji ou nom officiel).

- ✅ **2e passe d'enrichissement (CMA / DG COMP / TDnet / HKEX)** :
  - `lib/pdf.ts` : `fetchPdfText(url)` via `unpdf` (lib pure-JS ESM, sans dépendance native). Cap à 60k chars.
  - `lib/enrich.ts` : `enrichDealFromDocument(deal, docText)` → 2e appel Claude focalisé "prix only" avec garde-fous (NEVER replace known price with 0, NEVER replace `$X.XB` with `TBD`, conversion 億/兆 → English scale). Merge défensif.
  - `lib/discovery-apac.ts` : pour chaque candidat TDnet/HKEX, fetch le PDF via `c.url` (qui EST déjà l'URL du PDF) → enrich → insert.
  - `lib/sources/cma.ts` : nouveau `findCmaCasePdf(caseUrl)` scrape la page case sur gov.uk pour trouver le PDF Decision/Final Report (priorité keywords) → fetch → enrich.
  - `lib/sources/dg-comp.ts` : étendu `DgCompCase.decisionPdfUrl` ; nouveau `pickFirstPdfFromCase` + `deepFindPdfUrl` walkent `decisions / caseAttachments / pressReleases / publications` du JSON Open Data → enrich.
  - `lib/discovery-eu.ts` : branche les 2 enrichissements ; logs `ENRICHED ... :: before → after`.

- ✅ **Bouton 💰 Enrich missing prices** dans `/admin/review` (server action `reEnrichQueueItems` dans `app/admin/review/actions.ts`) : retro-enrichit en 2 passes — (1) items `review_queue.statut='en_attente'` avec source_url (modifie `proposition.deal` en place) ; (2) `deals` rows avec `valeur` vide/TBD ou `price.o = 0`, lookup source dans `deal_updates._creation`, écrit un audit row `_enrich_price` après update. Lock dédié `reEnrich`.
  - **Premier run côté humain** : `candidates queue=0 deals=141 (37 of 141 deals have source_url)` → `DONE :: enriched=3 unchanged=13 skippedNoPdf=21`. Enrichissements réussis (tous TDnet) : **Makiya** `v=TBD pr.o=0 → v=¥4.5B pr.o=1031`, **Axel Mark** `v=TBD pr.o=0 → v=¥900M pr.o=20`, et un deal `nm="TBD"` (call gaspillé). DG COMP map = 3894 cases (confirme la profondeur de la source). 21 skipped = URLs SEC (sautées par design : 1re passe avait full text) ou CMA pages sans PDF Decision/Final Report parseable. 13 unchanged = Claude a vu le doc mais pas trouvé d'info nouvelle (souvent activistes 13D ou notices courtes).
  - **Petits fixes à faire à la prochaine session** : (a) skip les deals avec `nm IN ('TBD','','Unknown')` avant l'enrich (évite les calls gaspillés) ; (b) dédupliquer `deal_updates._creation` quand un même deal apparaît plusieurs fois dans le map source (Gold Resource Corporation est apparu 2× dans les logs).

- ✅ **Colonne "Size" triable** dans la table des deals (`app/components/DealTable.tsx`, position col 2 sur 8) :
  - `app/data/deals.ts` : helpers `dealCapUSD(v)` + `fmtCap(usd)` ; FX statiques pour ~18 devises (USD/EUR/GBP/JPY/CHF/AUD/CAD/CNY/INR/SAR/AED/KRW/HKD/SGD/TWD/BRL/MXN/ZAR/NZD). Parse `$13.9B`, `€11.7B`, `£3.8B`, `¥320B`, `A$9.1B`, `CHF 4.2B`, `$147B cap`, `SAR 12B`, `₹500B` → numeric USD ; "TBD"/null → 0 (tombe au bas du tri descendant). Affichage `$X.XB` / `$XXM` / `—`. Grille CSS étendue à 8 colonnes (3 lignes touchées dans `app/globals.css` : default + medium + small breakpoints).
  - `app/components/DealUniverse.tsx` : nouveau case `"size"` dans le comparateur.

- ✅ **Prompts de prix renforcés (US + EU + APAC)** : section dédiée `# Deal value & price (CRITICAL — do not skip)` ajoutée aux 3 prompts système ; emphase sur extraction systématique de `v` (transaction value / equity value / enterprise value) et `pr.o` (per-share offer) quand la source les dévoile, anti-hallucination préservé.

- ✅ **Phase 5 (backfill historique) enregistrée dans la feuille de route** (section 10 de ce CLAUDE.md). Ordre d'attaque : (1) DG COMP 1990-2026 — 10,232 cases déjà dans le JSON Open Data, ~6-8k deals exploitables ; (2) SEC EDGAR 2001-2026 — ~12-20k filings ; (3) HKEX/ASX/SGX live d'abord ; (4) CMA 2014-2026. Coût estimé Claude API : ~75-150 USD pour ~15-20k extractions avec prompt caching.

**À faire à la prochaine session (ordre suggéré) :**
1. Observer les résultats du bouton 💰 Enrich missing prices lancé en fin de session (logs `[reEnrich][queue] ENRICHED ...` et `[reEnrich][deals] ENRICHED ...`).
2. **ASX (Australie)** : créer `lib/sources/asx.ts` (Market Announcements Atom/RSS), brancher dans `discovery-apac.ts` à côté de TDnet + HKEX.
3. **SGX (Singapour)** : créer `lib/sources/sgx.ts` (SGXNet), même pattern.
4. Quand APAC live est complet → attaquer Phase 5 historique (DG COMP d'abord, batch nocturne).

**Branche en cours** : `claude/create-claude-md-memory-o4d1u`. Dernier commit (24d4105) = "reEnrich: also process approved deals, not just queue items".

---

**Session 2026-06-01 — ASX live + petits fixes reEnrich + ASX 2nd-pass deferred** :

- ✅ **Petits fixes reEnrich** (`app/admin/review/actions.ts`) : skip `nm IN ('TBD','','Unknown')` (compteur `skippedNoName`) ; dédup par `source_url` dans la passe deals (compteur `skippedDupUrl`). Funnel observé : `skippedNoName=1 skippedDupUrl=3` confirme les fixes en place.

- ✅ **ASX (Australie) live = 3e source APAC** (`lib/sources/asx.ts` + branchement dans `discovery-apac.ts`). Plusieurs itérations pour converger :
  - URL pattern : l'endpoint principal qui marche = `https://www.asx.com.au/asx/v2/statistics/prevBusDayAnns.do` (renvoie la veille business day, ~1.2 MB HTML, ~527 disclosures).
  - Autres probes en fallback (weekly endpoint = formulaire de recherche, todayAnns = vide tôt le matin).
  - Détection des pages "no announcements" et "search form sans PDF" pour passer au probe suivant.
  - Regex : anchore sur `<td>CODE</td>` (3-4 chars alphanum) + date `DD/MM/YYYY` + anchor `displayAnnouncement.do?display=pdf&amp;idsId=NNNNNN` ; HTML-decode `&amp;` → `&`.
  - Prompt système APAC enrichi avec section ASX dédiée (Corporations Act Ch 6 bids, Pt 5.1 schemes, BIDDER'S STATEMENT / TARGET'S STATEMENT, ASIC/ACCC/FIRB, 3-letter tickers BHP/CBA/etc.).
  - ~25 mots-clés M&A en pré-filtre (TAKEOVER / SCHEME OF ARRANGEMENT / MANDATORY UNCONDITIONAL CASH OFFER / SUBSTANTIAL HOLDER / etc.).
  - Test live : `parsed 527 rows → keyword-filtered 42 M&A-relevant → 30 envoyés à Claude → 1 inséré (Coking Coal Assets)`. La majorité des "substantial holder" sont des passive funds (BlackRock/Vanguard/State Street/MUFG) correctement classés `NOT_DEAL` par Claude.

- ⚠️ **ASX 2e passe (enrich PDF) NON RÉSOLUE — deferred** : l'URL `displayAnnouncement.do?display=pdf&idsId=N` renvoie une page de **disclaimer "Access to this site"** (HTML 4729 bytes) au lieu d'un PDF. `lib/pdf.ts` détecte maintenant les réponses non-PDF (check `%PDF-` magic) et tente plusieurs follow-ups (embed/iframe/object src, meta refresh, JS redirect, .pdf href). J'ai aussi câblé une POST sur `announcementTerms.do` avec `agree=true&action=Agree` → renvoie `302 + 5 cookies stored`, mais la requête PDF suivante avec ces cookies retombe sur la **même page disclaimer**.
  - **Diagnostic** : ASX utilise probablement un flow "two-step" : (1) GET disclaimer page pour créer la JSESSIONID, (2) POST agrément avec cette même JSESSIONID, (3) GET PDF avec le cookie persistent. Mon flow actuel saute l'étape 1, donc le serveur ne lie pas mon agrément à un cookie réutilisable.
  - **Solution future** (1-2 itérations) : ajouter dans `lib/pdf.ts` un cookie jar partagé qui (a) GET la disclaimer page d'abord pour récupérer la JSESSIONID, (b) POST l'agrément avec ce même cookie, (c) re-fetch le PDF avec le cookie persisté. Ou plus pragmatique : trouver une URL ASX alternative qui sert directement le PDF sans disclaimer.
  - **Impact pratique faible** : la 1re passe ASX insère bien les deals dans la queue, et les titres ASX donnent rarement le prix de toute façon (Schemes/Bidder's Statements oui, mais les autres non). L'humain peut compléter le prix à l'approbation.

- ✅ **Améliorations `lib/pdf.ts`** au passage : check PDF magic number (`%PDF-`) avant unpdf, suivi des URLs embarquées (embed/iframe/object/meta-refresh/JS-redirect/href.pdf), dump diag 1800 chars du body quand aucun match trouvé, Referer + redirect:follow par défaut.

- ✅ **Yamadai enrichi en cours de session** : `[reEnrich][deals] ENRICHED :: Yamadai :: v=TBD pr.o=601 → v=¥667M pr.o=601`. Preuve que la 2e passe rétroactive continue d'améliorer les deals approuvés au fil des runs.

**État de la queue review en fin de session :**
- ~5 candidats TDnet en attente (V-Tex/Kitz, Yamadai, Landix, Sushimasu, TIGEREYE) — certains avec prix enrichis depuis le PDF
- ~3 candidats HKEX en attente (Ritz-Carlton Perth, Extrawell, Oceanking) — sans prix (PDF HKEX rarement disclosé en headline)
- 1 candidat ASX (Coking Coal Assets) — sans prix (disclaimer ASX bloque la 2e passe)
- Le bouton 💰 Enrich missing prices a confirmé que les SEC URLs sont sautées par design (1re passe avait full text), les CMA pages ne contiennent souvent pas de PDF Decision parseable, et DG COMP marche quand le JSON Open Data fournit une URL.

**À faire à la prochaine session (ordre suggéré) :**
1. **SGX (Singapour)** — créer `lib/sources/sgx.ts` (SGXNet), brancher dans `discovery-apac.ts`, étendre le prompt avec section SGX (Securities and Futures Act, MAS regulator, 3-4 char tickers).
2. **ASX 2nd-pass cookie jar** (optionnel, low priority) — flow 3-step pour débloquer le PDF derrière le disclaimer ASX.
3. Quand APAC live est complet (TDnet + HKEX + ASX + SGX) → attaquer **Phase 5 historique** : DG COMP 1990-2026 d'abord (3893 PDFs déjà mappés dans la session, ~6-8k deals exploitables après dédup), batch nocturne avec rate-limiting Claude.
4. Petits nettoyages : (a) supprimer les `Warning: TT: undefined function` et `cMapUrl` warnings d'unpdf qui polluent les logs ; (b) ajouter un compteur `skippedNoName` aussi à la passe queue (actuellement seulement deals).

**Branche en cours** : `claude/create-claude-md-memory-o4d1u`. Dernier commit (87216b1) = "PDF: accept ASX terms before fetching disclosure PDFs".

---

**Session 2026-06-02 — SGX tenté + ASX 2nd-pass résolu** :

- ❌ **SGX (Singapour) — abandonné, nécessite token d'auth** :
  - Créé `lib/sources/sgx.ts` avec 7 probes en cascade (api.sgx.com v1.1/v1.0, api2.sgx.com, sgx.com/api, links.sgx.com, opendata.sgx.com, RSS) — testé sur Origin/Referer/X-Requested-With headers + détection SPA shell + ASP.NET error page.
  - Verdict : `api.sgx.com/v1.1` répond **401 (Unauthorized)** — le SGX SPA bundle un token JWT/API key dans son JS qu'on ne peut pas extraire trivialement sans s'enregistrer sur leur portail développeur. `api2.sgx.com` = 404. `sgx.com/api/*` = catch-all Angular SPA shell (détecté + skip). `links.sgx.com` = ASP.NET legacy qui renvoie "No Record Found" (endpoint réel mais mauvais paramètres).
  - Branchement dans `discovery-apac.ts` quand même fait (4e branche `Promise.allSettled`, type result étendu avec `sgxScanned`, section SGX dans le prompt système avec Takeovers Code / Listing Rules Ch 10 / SIC/MAS/CCCS / tickers D05/U11/Z74/C6L/Y92). Si un jour on obtient un token, le code est prêt — juste à brancher l'auth header.
  - **Couverture APAC live finale : 3/4** — TDnet (Japan) + HKEX (Hong Kong) + ASX (Australia). SGX reste à brancher quand on aura le token.

- ✅ **ASX 2nd-pass (PDF derrière disclaimer) RÉSOLU** :
  - Flow 3-step implémenté dans `lib/pdf.ts` :
    1. **GET** trigger URL `displayAnnouncement.do?display=pdf&idsId=N` → serveur crée JSESSIONID + renvoie HTML disclaimer avec `<form>`
    2. Parser le form : action `announcementTerms.do`, hidden inputs (`pdfURL` notamment), bouton submit affirmatif (préfère "Agree/Accept/Yes" sur "Decline" via regex)
    3. **POST** au form action avec : cookies du seed GET + hidden inputs + submit name/value affirmatif → serveur marque la session "agreed" (status 302 + 2 cookies en plus)
    4. **GET** original URL avec cookies fusionnés (8 cookies total) → serveur sert le vrai PDF
  - Helpers `extractCookies(res)` + `mergeCookies(a, b)` factorisés.
  - **Test live confirmé** : Coking Coal Assets enrichi `v=TBD → v=A$3.1M`.

- ✅ **Nouveaux deals insérés cette session** (8 total via le pipeline live + reEnrich) :
  - 🇯🇵 **P-Sankoshouji** acquise par Sadoshima (TDnet)
  - 🇯🇵 **Mitsui Sumitomo Construction Road** rachetée par Mitsui Sumitomo Construction (TDnet)
  - 🇭🇰 **International Entertainment** enrichi `v=TBD → v=HK$1.6B` (HKEX 2e passe)
  - 🇦🇺 **Qoria** + **Wakeling Automotive / PWR Holdings** (ASX 1re passe)
  - 🇦🇺 **Coking Coal Assets** enrichi rétroactivement `v=TBD → v=A$3.1M` après débloquage ASX 2nd-pass

**État de la couverture pipeline live à la fin de la session** :
| Région | Source | 1re passe | 2e passe (enrich PDF) |
|---|---|---|---|
| 🇺🇸 US | SEC EDGAR | ✅ | N/A (full text 1re passe) |
| 🇬🇧 EU | CMA (gov.uk Atom) | ✅ | ✅ |
| 🇪🇺 EU | DG COMP (Open Data JSON) | ✅ | ✅ (3894 PDFs mappés) |
| 🇯🇵 APAC | TDnet (Tokyo) | ✅ | ✅ |
| 🇭🇰 APAC | HKEX (titleSearchServlet JSON) | ✅ | ✅ |
| 🇦🇺 APAC | ASX (prevBusDayAnns.do) | ✅ | ✅ (3-step disclaimer flow) |
| 🇸🇬 APAC | SGX | ❌ token requis | — |

**À faire à la prochaine session (ordre suggéré) :**
1. **Phase 5 — Backfill historique DG COMP** : le gros prize. 3894 PDFs déjà mappés dans le map cas→pdfUrl ; ~6-8k deals exploitables après dédup. Stratégie : nouveau bouton "Run historical batch" dans `/admin/review` qui boucle sur tous les cases DG COMP (statut closed/cleared/blocked = outcome connu → `proba_close=100`, `spread=0`, `statut="Closed"`). Rate-limit Claude à ~50 req/min Tier 1. Coût estimé ~$30-50.
2. **Phase 5 SEC EDGAR 2001-2026** : ~12-20k filings, ~6-10k deals uniques. 2-3 nuits de batch après DG COMP.
3. **SGX si on obtient un token dev** — sinon classer comme "couverture APAC 3/4, SG marché trop petit pour justifier l'effort d'inscription".
4. Petits nettoyages : (a) supprimer les `Warning: TT: undefined function` et `cMapUrl` d'unpdf qui polluent les logs ; (b) ajouter un compteur `skippedNoName` aussi à la passe queue (actuellement seulement deals).
5. Régler l'horloge Windows (warning `JWT issued at future` sur Supabase) — paramètres Windows → Heure Internet.

**Branche en cours** : `claude/create-claude-md-memory-o4d1u`. Dernier commit (8b729bd) = "PDF: prefer the affirmative ASX submit button".

---

**Session 2026-06-07 — Extraction nm/acq dans 2e passe + chemin local enregistré** :

- ✅ **Préférence "session-start" enregistrée** dans CLAUDE.md (section 9) — surface systématique des commandes PowerShell de lancement + URL locale en début de chaque session. Le **dossier de travail confirmé** côté humain est `C:\Users\loren\Documents\specialsitsintel` (sur la branche `claude/create-claude-md-memory-o4d1u`). Le dossier orphelin `C:\Users\loren\specialsitsintel` (sur `main`, juste l'initial commit) est à supprimer un jour pour éviter la confusion.

- ✅ **Extraction nm/acq dans la 2e passe** (`lib/enrich.ts` + `lib/discovery-apac.ts`) — répare le pain point principal "tonnes de TBD" en queue :
  - **Prompt enrich étendu** avec règles d'extraction `nm`/`acq` + patterns japonais (公開買付者=acquirer, 対象者/対象会社=target, schéma "AによるBの株式取得", MBO SPVs reconnus avec leurs noms "BCJ-XX 株式会社"). Le merge défensif override `nm`/`acq` UNIQUEMENT si la base est `useless` (TBD/empty/Unknown) ET le patch a un vrai nom — jamais remplacer un vrai nom 1ère passe.
  - **EnrichPatch type étendu** avec `nm` + `acq`. Helper `isUselessName(n)` exporté pour réutilisation.
  - **Dedup intelligent dans `discovery-apac`** : DUP_NAME skippé quand 1ère passe → `nm=TBD` (dedup sur "tbd" est non-sens et bloquait des vrais nouveaux deals). Enrich lancé AVANT le dedup, puis re-check DUP_NAME avec le nom corrigé. `existingNames.add(...)` filtre les useless pour ne jamais polluer le set.
  - **Log ENRICHED amélioré** : montre `nm/acq/v/pr.o` before→after au lieu de juste v/pr.o.

- ✅ **Test live confirmé — meilleur run APAC jamais fait** :
  - `[discovery-apac] funnel: scanned=67 candidates=19 inserted=13` (vs 1-2 d'habitude)
  - Extractions remarquables :
    - 🇯🇵 TDnet `TBD / Dual Tap` → **`City Index Hospitality / Dual Tap`** + `v=¥220M`
    - 🇯🇵 TDnet `LINK&M / TBD` → `LINK&M / **Tokio Co., Ltd. and Yuki Co., Ltd.**`
    - 🇭🇰 HKEX `Con Aero Tech / TBD` → **`Con Aero Tech / Mobile Acquisitionco, LLC`** + `v=$535.4M pr.o=0.419`
    - 🇦🇺 ASX `MCE Systems / TBD` → **`MCE Systems / Advanced Innergy Solutions Australia`**
  - Workflow QUEUE MAINTENANCE complet : Enrich (+1 deal V-Tex `pr.o=10375`) → ✅ Approve all clean (**6 inserted** dans `deals` : Ayumi Pharm, G-Genie, City Index, T&D Financial, New Focus, Con Aero Tech) → 7 leftover en queue (v=TBD) pour review manuel.

- ⚠️ **Petits trucs à clarifier au prochain refresh du prompt** (pas urgents) :
  - Claude écrit parfois `acq=N/A` au lieu de `acq=TBD` (vu sur Brainchip Holdings ASX) — le prompt dit TBD, à durcir.
  - `New Focus Auto Tech Holdings / New Focus Auto Tech Holdings` — même nom buyer/seller (la société qui disclose) ; faux positif probable, à filtrer en post-process si récurrent.

**État queue à la fin de session :** 7 candidats avec `v=TBD` (Nippon Dry Chemical, Wiseman, Hakodate Wine, LINK&M, Luk Hing Entertainment, MCE Systems, Brainchip Holdings) — l'humain tranche à la main ou rejette si pas d'info supplémentaire qui arrive.

**À faire à la prochaine session (ordre suggéré) :**
1. **Lancer le 📚 DG COMP backfill pour de vrai** — le scaffold est ready depuis 2026-06-03. Premier clic, observer le 1er run de 300 cases (~6 min, ~$3-5), valider, puis re-cliquer 20-25 fois.
2. **Per-deal source badge dans `DealTable`** — pastille à côté du nom (SEC / CMA / DG COMP / TDnet / HKEX / ASX / Seeded). UX win immédiat sur `/`.
3. **Refresh du prompt enrich** pour fixer le `N/A` au lieu de TBD + détecter le cas "même nom buyer/seller".
4. **Phase 5 SEC EDGAR backfill** : même pattern que DG COMP mais pour les US.

**Branche en cours** : `claude/create-claude-md-memory-o4d1u`. Dernier commit (a7bb5ff) = "CLAUDE.md: record the confirmed local project path".

---

**Session 2026-06-03 — Nettoyage logs + admin UX + Phase 5 scaffold + dashboard + bulk approve + stats strip** :

- ✅ **Logs propres : filtre pdfjs noise** (`lib/pdf.ts`) — helper `silencePdfjsNoise()` swap temporairement `console.log` + `console.warn` pendant l'extraction PDF et bloque 5 patterns bruyants connus (`TT: undefined function`, `loadFont`, `cMapUrl`, `Indexing all PDF objects`, `getHexString`). Vrais warnings préservés. Plus de pollution dans les terminaux dev (10-15 lignes de bruit en moins par enrich).

- ✅ **Bouton 🗑 Reject TBD items** (`actions.ts` + `page.tsx`) — bulk-rejette tous les items `en_attente` dont `proposition.deal.nm` ∈ {TBD, '', Unknown, Unknown target}. Réutilise le predicate `isUseless` de reEnrich. Lock `rejectAllTbd`.

- ✅ **Phase 5 scaffold — bouton 📚 DG COMP backfill (300/click)** (`actions.ts` + `page.tsx`) :
  - Pull les 10k+ cases DG COMP (no date filter), dédup contre `deals.nom` normalisé + `deal_updates.source_url` (idempotent à 100%)
  - Filtre les cases avec `decisionPdfUrl` et non déjà traitées
  - Process 300 cases par clic (~6 min wall clock à 1.2s rate-limit = ~50 req/min Tier 1)
  - Insert direct dans `deals` (skip queue — outcomes connus) avec `statut="Closed"`, `spread=0`, `proba_close=100`, `ev=0`
  - Audit row `_creation` dans `deal_updates` avec source URL → la prochaine run sait quels cases ont déjà été traités
  - Prompt focalisé "historical" qui reconnaît `Cleared` / `Cleared with remedies` / `Blocked` + score G/A/R par niveau de remède
  - Withdrawals / no-jurisdiction findings → `is_deal: false`
  - **Pas lancé ce soir** — scaffolding seulement. Coût estimé total ~$30-50 sur 20-30 clics pour les ~6-8k deals exploitables.

- ✅ **Reorg `/admin/review` toolbar en 4 groupes labellisés** (`page.tsx` + helper `ToolbarGroup`) :
  - **DISCOVER NEW DEALS** : 🇺🇸 US (SEC) / 🇪🇺 EU (CMA + DG COMP) / 🌏 APAC (TDnet + HKEX + ASX)
  - **UPDATE EXISTING DEALS** : ▶ Quick / ▶▶ Full
  - **QUEUE MAINTENANCE** : 💰 Enrich missing prices / ✅ Approve all clean / 🗑 Reject TBD items
  - **HISTORICAL BACKFILL (PHASE 5)** : 📚 DG COMP backfill (style amber pour signaler action lourde)
  - Chaque groupe a un label mono uppercase + une description en hint sous les boutons. Labels longs raccourcis ("🇺🇸 US (SEC EDGAR)" au lieu de "🇺🇸 Discover US deals").

- ✅ **Mini-dashboard `/admin`** (`app/admin/page.tsx`) — 3 nouvelles sections sous les KPIs commerciaux existants :
  - **COVERAGE** : deals par région (US/EU/APAC/Other avec %) + par source (Seeded/SEC/CMA/DG COMP/TDnet/HKEX/ASX, bucketé via URL pattern dans `deal_updates._creation`)
  - **DATA QUALITY** : % avec valeur (`v ≠ TBD`) / % avec offer price (`pr.o > 0`) / Active vs Closed split
  - **PIPELINE ACTIVITY** : queue counts (en_attente / approuve / rejete) + breakdown par source des pending + "Last approved deal" en relatif (`5h ago`, `2d ago`...) avec détail per-source pour repérer une source morte
  - Helpers `DashSection` + `DashCell` qui matchent le look existant `port-kpi`.

- ✅ **Bouton ✅ Approve all clean** (`actions.ts` + `page.tsx`, dans QUEUE MAINTENANCE) — bulk-approuve les `en_attente` qui sont "complets" :
  - `proposition.kind === "new_deal"` (les updates restent manuels — MAJEUR/MINEUR critique)
  - `nm` valide (pas TBD/empty/Unknown)
  - `v ≠ TBD` (a une deal value)
  - `confiance ≥ 75`
  - Même flow que `approveItem` single (insert deals + `_creation` audit + queue status='approuve'), avec `nextId` incrémenté localement après un seul SELECT MAX(id)+1 au début (lock empêche concurrent runs)
  - Compteurs au funnel : `inserted / errors (skipped: noName / noValue / lowConf / updates)`
  - Workflow naturel triade : enrich → approve all clean → reject leftovers.

- ✅ **Stats strip réactive sur `/`** (`DealUniverse.tsx` + composants `StatsStrip`/`StatsCell`) — petite barre mono entre la filter bar et la deal table, qui montre pour les `filtered` deals :
  - `Shown` (count après filtres) · `Active` / `Closed` avec % · `With value` (%) · `With offer price` (%) · `Total cap` (USD normalisé via `dealCapUSD` + `fmtCap`)
  - Recompute reactif sur le même `useMemo(filtered)` — pas de state additionnel
  - `CLOSED_STATUSES = {closed, blocked, dead, terminated, withdrawn}` — tout le reste est actif
  - Cachée si filtered vide.

**État final ce soir :**
| Surface | Avant | Après |
|---|---|---|
| Logs dev | bruit pdfjs tous les enrich | propre, seulement vrais signaux |
| `/admin/review` toolbar | 8 boutons en 1 ligne wrap | 4 groupes empilés labellisés |
| `/admin` overview | 4 KPIs commerciaux | + Coverage / Data quality / Pipeline activity |
| Queue maintenance | manuel item par item | Enrich → Approve clean → Reject TBD (3 bulk actions) |
| `/` deal table | filter bar seule | + stats strip réactive (Total cap incluse) |
| Phase 5 | plan documenté | scaffolding ready-to-click |

**À faire à la prochaine session (ordre suggéré) :**
1. **Lancer le bouton 📚 DG COMP backfill** — observer le 1er run de 300 cases (~6 min, ~$3-5), valider que les inserts se font bien et que la dédup tient. Re-cliquer 20-25 fois pour traiter ~6k deals historiques.
2. **Phase 5 SEC EDGAR 2001-2026** : même pattern que DG COMP backfill mais pour SEC EDGAR full-text search.
3. **Améliorer extraction nom acquéreur TDnet** (option B encore deferred ce soir) : prompt 2e passe pour extraire les deux noms depuis le PDF lui-même, réduit `CANDIDATE TDnet :: X / TBD`.
4. **Per-deal source badge dans `DealTable`** : pastille à côté du nom (SEC / CMA / DG COMP / TDnet / HKEX / ASX / Seeded) pour visibilité immédiate.
5. **SGX si on obtient un token dev** — sinon classer comme "couverture APAC 3/4 acceptée".
6. **Horloge Windows** (warning `JWT issued at future`) — paramètres Windows → Heure Internet.

**Branche en cours** : `claude/create-claude-md-memory-o4d1u`. Dernier commit (ed934ca) = "DealUniverse: inline stats strip below the filter bar".

---

**Session 2026-05-31 — Couverture APAC live + 2e passe + colonne Size** (état à la coupure) :
4. Quand APAC live est complet → attaquer Phase 5 historique (DG COMP d'abord, batch nocturne).

**Branche en cours** : `claude/create-claude-md-memory-o4d1u`. Dernier commit (24d4105) = "reEnrich: also process approved deals, not just queue items".

---

**Session 2026-05-25 / 2026-05-29 — Phase 3 fondation + EU + admin** (archivée) :

- **Phase 3 — Pipeline (fondation faite, attente activation)** : `@anthropic-ai/sdk` ; `lib/anthropic.ts` (client paresseux, model `claude-sonnet-4-6`) ; `lib/sources/sec-edgar.ts` (full-text search + fetch texte) ; `lib/pipeline.ts` (orchestrateur : SEC → extraction Claude JSON via system prompt cacheable → garde-fous **MAJEUR/confiance<85/source unique = review_queue**, sinon = `deals` + `deal_updates`) ; `/api/cron/run` (Bearer `CRON_SECRET`) + `vercel.json` (06:00 UTC) ; `/admin/review` (Approuver / Rejeter + « Lancer maintenant » via server actions). **À activer** : ajouter `ANTHROPIC_API_KEY` et `CRON_SECRET` dans `.env.local`, puis tester via le bouton « Lancer maintenant » dans `/admin/review`. Déploiement Vercel requis pour le Cron quotidien.

- **Phase 2 — Admin (fait)** : `lib/admin.ts` → `requireAdmin()` (404 si rôle ≠ admin). Dossier `app/admin/` : layout avec nav (Vue d'ensemble / Utilisateurs / Deals), page Overview (KPIs users par tier, abos actifs, MRR estimé, deals en base), page Users (changer tier + role via server actions), page Deals (changer `min_tier`). Toutes les mutations re-vérifient le rôle admin et utilisent `service_role` côté serveur. Pour passer admin : `update public.profiles set role='admin' where email='…'` dans le SQL Editor.

- **Phase 1 — Auth (fait)** : email + mot de passe via `@supabase/ssr`. `lib/supabase/client.ts` (navigateur, cookies) + `lib/supabase/server.ts` (`createClient` session + `createAdminClient`) + `proxy.ts` (ex-middleware, rafraîchit la session). Route `app/auth/confirm/route.ts` (confirmation + récupération) + page `app/auth/reset-password`. Modale Login = connexion / inscription / mot de passe oublié. Sidebar = email + déconnexion quand connecté.
- **Phase 1 — Stripe (fait)** : `lib/stripe.ts` (client paresseux + mapping tier↔price) ; `scripts/stripe-setup.ts` (`npm run stripe:setup`) ; migration `0002_stripe.sql` (`profiles.stripe_customer_id` + index unique abo). Routes `app/api/stripe/{checkout,webhook,portal}` : checkout auth serveur ; webhook **signé + idempotent** → met à jour `subscriptions` + `profiles.tier` ; portal. Boutons `CheckoutButton` (Analyst sur Home) + `PortalButton` (sidebar). **Testé** : paiement test → `tier` passe à `analyst`. `.env.local` contient aussi `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_*`.
- **Phase 1 — Restriction par palier (fait)** : `lib/deals.ts` → `getDealsForTier(tier)` filtre CÔTÉ SERVEUR (free = 5 deals max, `ai`/`desc`/`pr` retirés avant envoi ; payant = tous selon `min_tier`). `page.tsx` est dynamique (`force-dynamic`) et lit le `tier` du profil via la session. `DealUniverse` affiche un bandeau d'aperçu, `DealDetail` masque IA/scoring/graphique en free. `KpiBar` utilise `getAllDeals()` (stats agrégées publiques). Migration `0003_tier_policy.sql` = policy RLS `tier ≥ min_tier` (défense en profondeur, **à exécuter dans le SQL Editor**).
- **À noter** : `min_tier` de tous les deals = `analyst` par défaut → un abonné Analyst+ voit les 213 ; le free voit un aperçu de 5. Pour exposer certains deals au palier free, mettre leur `min_tier = 'free'`.

- **Stack** : Next.js 16 (App Router, TypeScript) sans Tailwind. Maquette de référence conservée dans `reference/specialsitsintel_premium_2.html`. Design system porté tel quel dans `app/globals.css` (tokens + polices DM Mono / Syne / Instrument Serif).
- **Coque** : `Sidebar` (+ nav mobile hamburger/`mob-nav`), `KpiBar` (count/spread/proba **calculés** depuis les deals), `Ticker` dans `app/layout.tsx` (persistants sur toutes les pages).
- **8 routes front faites** : `/` (Deal Universe complet : `DealTable` + `DealDetail` avec graphique SVG `PriceChart`, alert-strip « LIVE INTEL », vue « Upcoming Catalysts », cross-link Strategies), `/home`, `/portfolio` (tracker P&L/Kelly, localStorage), `/strategies`, `/market-regime`, `/historical` (graphiques SVG), `/regulators`, `/glossary`.
- **Modales** : `ModalProvider` + `useModal` + `ModalButton` (Request Access, Contact Sales, Log in) — formulaires + validation + état succès ; reliées depuis Sidebar et Home. Auth réelle en Phase 1.
- **Données** : `app/data/deals.ts` (213 deals + types/helpers) ; `app/data/content.ts` (STRATS/REGS/GLOS/CUR_REGIME/MACRO/REGIMES/HIST/ALERTS/CATALYSTS).
- **Supabase ACTIVÉ** : `supabase/migrations/0001_init.sql` (6 tables + RLS + trigger profil + **GRANTs** de rôles) exécuté ; projet créé ; `.env.local` rempli (URL + anon + service_role) ; `scripts/seed-deals.ts` (`npm run seed`) → **213 deals chargés**. `lib/supabase/server.ts` (client `service_role`) + `lib/deals.ts` (`getDeals()` lit Supabase, fallback local si pas d'env). `page.tsx` (Universe) = Server Component qui lit côté serveur → **lit désormais la vraie base**.
  - *Piège rencontré* : `42501 permission denied for table deals` → corrigé par les `GRANT` ajoutés à la migration (la RLS reste le garde-fou des lignes).
- **Reste (hors Phase 0)** : seul *nice-to-have* non porté = chart plein écran (zoom). Pour la prod, prévoir `export const dynamic` sur `/` quand le filtrage par palier par utilisateur arrivera (Phase 1).
- **Validé en local** (Windows, Node 24) : `npm install` + `npm run dev` → `http://localhost:3000`. Supabase activé côté humain.
- **Branche de dev** : `claude/create-claude-md-memory-o4d1u`. Vérifs faites à chaque étape : `tsc --noEmit`, `npm run lint`, `npm run build`, rendu HTTP. ⚠️ Conteneur headless : aucun contrôle visuel pixel-près ni interaction réelle — à confirmer en local.

---

**Session 2026-11-12 — v2 REBUILD (5 steps)** :

Voir Section 0 en tête de ce fichier pour le workflow courant. Historique des commits pour contexte :

- `c727135` — SQL migration 0005 : nouveau schéma deals avec 40+ colonnes nommées, timeline + category_data en JSONB, triggers auto pour `updated_at` et `log_deal_change()`. Drop `review_queue`, `sources`. `deal_updates` simplifié.
- `65f6746` — Step 1/5 : nouveau `app/data/schema.ts` (Deal type + derived helpers `annualisedSpread`, `daysToClose`, `impliedProbability`, `upcomingCatalysts`, `scoreGrade`) + `lib/deals-v2.ts` (Supabase reads + `sanitiseForClient` qui strip les Tier 7 provenance fields).
- `444f65e` — Step 2/5 : suppression du pipeline Claude complet (20 fichiers, 5908 deletions). `lib/pipeline.ts`, `lib/discovery*.ts`, `lib/enrich.ts`, `lib/pdf.ts`, `lib/sources/{sec,cma,dg,tdnet,hkex,asx,sgx,press}.ts`, `app/admin/review/`, `app/api/cron/run`, `scripts/seed-deals.ts`. Dependency `unpdf` retirée.
- `e3284f8` — Step 3/5 : migration de tous les composants au nouveau schéma. `app/data/deals.ts` devient un re-export mince de schema.ts + helpers UI (BADGE_CL, CLS, pcol, fmtCap, partyLabels, countryFlag). `lib/deals.ts` re-export de deals-v2.ts. DealTable, DealDetail, PriceChart, KpiBar, DealUniverse, Catalysts, Portfolio, home/page, root page tous migrés. `lib/sources/market-data.ts` runMarketPriceRefresh refactorisé pour le nouveau schéma. `lib/alerts.ts` supprimé.
- `d2074ae` — Step 4/5 : admin rewrite. Nouveau `DealForm.tsx` single-page avec sections repliables, `app/admin/deals/{page,new,[id]}/page.tsx`, server actions (createDeal, updateDeal, deleteDeal, generateCommentary). `lib/anthropic.ts` refactorisé pour `generateDealCommentary()` seule (Reorg-style terse voice, ~120 mots, ~$0.002/call).

**Branche** : `claude/create-claude-md-memory-o4d1u` + `main` synchronisés. Dernier commit = `d2074ae`.

**Ce qui reste à faire côté user avant utilisation live** :
1. **Run `supabase/migrations/0005_rebuild_deals.sql`** dans Supabase SQL Editor (wipe les 82 deals actuels + crée le nouveau schéma, drop `review_queue` + `sources`).
2. Vérifier que ton profile a bien `role='admin'` dans la table `profiles` — sinon la RLS bloque les writes immédiatement après migration.
3. Vérifier que `ANTHROPIC_API_KEY` reste présent dans Vercel env vars (pour le bouton Generate commentary).
4. Aller sur `/admin/deals/new` et créer le premier deal manuellement.
5. **Sources macro** (BLS, OANDA, Kitco, CoinGecko, Trading Economics, Investing, Reuters) pas encore intégrées — à construire plus tard quand on veut enrichir la Market Regime page ou le ticker.
