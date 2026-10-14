# EnergyMind Tunisia — Analyse d'architecture Phase 1

> Document de travail interne à l'équipe (FR). Le livrable jury est en anglais : [project-proposal.md](project-proposal.md).
> Source principale : *EnergyMind Tunisia — TSYP14 Technical Challenge* (PDF, 3 pages) à la racine du repo.

**Légende utilisée partout :**

- **[EXIGÉ]** : écrit textuellement dans le document officiel.
- **[PROPOSÉ]** : notre choix de conception, non exigé. Il doit être justifié.
- **[P1]** : à livrer pour la Phase 1 (15/10/2026). **[P2]** : Phase 2 (12/12/2026). **[FUTUR]** : évolution production, hors concours.

---

## STEP 1 — Décomposition du challenge

### 1.1 Ce que dit le document (et seulement lui)

| Élément | Contenu officiel |
|---|---|
| **Problem statement** | Construire la *trust layer* des systèmes énergétiques tunisiens : une IA qui détecte quand les données ou les équipements sont défaillants, fautifs ou envoient de fausses informations, et qui **décide de façon transparente quand elle peut agir seule et quand un humain doit décider**. L'IA se place *entre les données énergétiques brutes et l'action automatisée*. |
| **Context** | Le réseau tunisien subit une pression croissante : pics saisonniers, renouvelables en forte expansion, compteurs intelligents de plus en plus nombreux, multiplication des objets IoT. Chacun est un point où un défaut, une mauvaise calibration ou une lecture biaisée peut corrompre silencieusement les données. Questions posées : *Can it be trusted? Who is accountable when it is wrong?* |
| **Scope (au choix)** | Microgrid · Factory power line · Smart-metered neighborhood · Simulated grid segment |
| **Goal 1 — Anomaly & Bias Detection** | Signaux : Voltage, Current, Power Quality, Smart-Meter Readings. À détecter : equipment faults, degraded sensors, biased readings, corrupted or falsified readings, natural equipment failures. **Distinguer un Genuine Grid Event (surge, outage) d'un Data-Quality Problem**, car ils exigent des réponses différentes. |
| **Goal 2 — Confidence & Explainability** | Chaque événement signalé doit avoir un verdict compréhensible et vérifiable : confidence score, plain-language explanation, auditable decision log, enregistrement de ce qui a été détecté, conclu et pourquoi. Approches encouragées : SHAP, LIME, rule-backed models, interpretable ensembles. Pas de *black-box scoring*. |
| **Goal 3 — Human-AI Escalation & Governance** | Définir ce que l'IA fait seule et quand l'humain décide : seuils pour les actions correctives automatiques, situations nécessitant une approbation humaine, **operator interface** (review / override / approval), traitement de l'*over-trust* et de l'*under-trust*. |
| **Goal 4 — Shared Learning (Noosphere)** | Concevoir et documenter comment plusieurs nœuds (factories, neighborhoods, microgrids) partagent anomaly patterns, calibration insights et relevant knowledge. Vie privée : quoi est partagé, quoi reste local, pourquoi. **A working single-node prototype is required. Multi-node sharing may remain a documented design.** |
| **Datasets** | Les données réelles labellisées sont rares, la **simulation est attendue**. Injection de synthetic faults, sensor drift, biased readings, falsified readings dans une baseline réelle ou réaliste (public sources, STEG open data, simulated equivalents). **Documenter comment les anomalies ont été générées.** |
| **Hints techniques** | Détection : Isolation Forest, Autoencoders, One-Class SVM, statistical outliers. XAI : SHAP, LIME, rule-backed scoring, readable decision logs. Escalade : rule-based thresholds, confidence-based routing. Collective defense : lightweight multi-agent concepts, federated concepts, documented sharing protocol. |
| **Évaluation** | Detection precision/recall · False-positive rate · Explanation quality · Response latency |
| **Livrables Phase 1** | (a) **Project Proposal** : Scope, Objectives, Data/anomaly-simulation plan, Preliminary design for each Challenge Goal. (b) **GitHub repo et/ou Kaggle notebook** : Dataset + code développé en Phase 1. |
| **Livrables Phase 2** | Full Project Report (complete workflow, escalation logic, collective-defense design), GitHub (full code, trained models, application files), Demo video, présentation 5 min (project, results, impact). |
| **Pitch** | Anglais · 5 min de présentation · 3 min de démo |
| **Notation** | Phase 1 (50 pts) : Adherence 10 · **Technical Approach 20** · Quality & Clarity 10 · Innovation 10. Final (45 pts) : Technical 20 · Prototype 10 · Live presentation 5 · Deliverables 10. Bonus (5 pts) : membres PES, IES, YP, PES+IES, et **business scope** (budget, implementation, production, continuous training, integration, deployment cost). |
| **Dates** | Infosession 17/09/2026 · **Phase 1 : 15/10/2026** · Phase 2 : 12/12/2026 |
| **Équipe** | Max 5 membres, ouvert aux Student Branches |

### 1.2 Ce que le document ne dit PAS (à ne pas inventer)

- Aucune mention de **LLM, RAG, agents conversationnels ou deep learning** au-delà des autoencoders. Le seul concept « agent » cité : *lightweight multi-agent concepts* pour la collective defense.
- Aucun **dataset imposé**, aucune **cible chiffrée** de performance, aucune **longueur ou format** de proposal, aucune stack technique imposée.
- Aucune exigence de **temps réel / streaming**.
- Le partage de *precision/recall* entre nœuds n'est pas listé au Goal 4. Il apparaît seulement dans « Evaluation ». Le partager est une **extension [PROPOSÉ]**, qu'on rattache aux *calibration insights*.

### 1.3 Lecture stratégique du barème

- *Technical Approach* pèse 20/50 en Phase 1. Le proposal doit donc être **techniquement profond**, pas seulement descriptif.
- *Adherence* (10) : on ajoute une **matrice de traçabilité** exigence → section, pour que le jury vérifie la couverture en 30 secondes.
- *Innovation* (10) : la différenciation viendra de l'**approche physics-informed** pour l'attribution réel/donnée, de l'*earned autonomy* et du protocole de partage *shadow-validated* (détails plus bas), pas d'un empilement de technologies.
- Bonus business (1 pt) : peu coûteux à obtenir avec une annexe chiffrée **à hypothèses explicites**.

---

## STEP 2 — Problem definition

### 2.1 Reformulation opérationnelle

Pour un segment du réseau observé par S capteurs hétérogènes (multi-résolution), le système doit, à chaque intervalle :

1. **Détecter** : quelque chose d'anormal se passe-t-il ? Où (quels capteurs) ? Depuis quand ?
2. **Attribuer** : est-ce **le monde physique** qui a changé, ou **la mesure** qui ment ?
3. **Quantifier la confiance** : à quel point sommes-nous sûrs du verdict ?
4. **Expliquer** : pourquoi, avec quelles preuves vérifiables ?
5. **Router** : agir seul (action réversible sur la donnée) ou escalader vers un humain ?
6. **Tracer** : tout consigner pour l'audit et l'apprentissage.

Sortie formelle d'un **incident** : `{capteurs, fenêtre, anomaly_score, classe ∈ {GRID_EVENT, EQUIPMENT_FAULT, DATA_QUALITY}, sous-type, probabilités calibrées, confiance, reason codes, explication, action recommandée, tier d'autonomie, versions modèle/policy}`.

### 2.2 L'insight central : le vrai problème est l'attribution, pas la détection

Un même symptôme, par exemple « le compteur M17 lit 262 V », a deux causes possibles :

- la tension est réellement à 262 V : surtension PV ou défaut amont, donc **genuine event** ;
- le capteur ment : biais, dérive, falsification, donc **data-quality problem**.

**Un détecteur mono-capteur ne peut pas les séparer**, puisque dans les deux cas la valeur est « anormale ». La séparation exige de l'**information extérieure au capteur suspect** :

| Source d'évidence | Événement réel | Problème de donnée |
|---|---|---|
| **Cohérence spatiale** : voisins, tête de départ | Plusieurs capteurs bougent ensemble | Capteur isolé |
| **Lois physiques** : P = V·I·PF, bilan d'énergie, chute de tension V–I | Respectées | Violées |
| **Contexte** : température, ensoleillement | L'explique (canicule → pic) | Ne l'explique pas |
| **Forme temporelle** | Onset/récupération typiques d'un phénomène électrique | Rampe linéaire (drift), plateau exact (stuck), répétition exacte (replay) |
| **Métadonnées** | — | Coïncide avec un remplacement ou une recalibration |

→ **Principe d'architecture n°1 [PROPOSÉ] : *physics-informed cross-validation of sensors*.** Chaque capteur est jugé par rapport à ce que la physique et ses voisins prédisent qu'il *devrait* lire. Ce principe est le cœur technique du projet.

### 2.3 Pourquoi 3 classes et pas 2 [PROPOSÉ, à valider]

Le document impose de distinguer *genuine grid event* et *data-quality problem*, mais liste aussi *equipment faults* et *natural equipment failures*. Une panne d'onduleur PV ou un mauvais contact chez un client est **physiquement réel** mais **local**, et appelle une **troisième réponse** (ordre de maintenance) :

| Classe | Nature | Réponse attendue |
|---|---|---|
| **A. GRID_EVENT** | Réel, étendu (plusieurs capteurs, réseau) | Ne jamais supprimer. Alerter l'opérateur, procédure réseau. |
| **B. EQUIPMENT_FAULT** | Réel, localisé sur un équipement | Ordre de maintenance, priorisation sécurité |
| **C. DATA_QUALITY** (dont falsification) | La mesure est fausse | Mettre la donnée en quarantaine, imputer pour l'aval, recalibrer. Si falsification : enquête humaine. |

La compatibilité avec l'énoncé est préservée : A + B = « réel », C = « data-quality ». On présentera la projection binaire **et** la vue à 3 classes.

### 2.4 Asymétrie des coûts d'erreur (essentiel pour la gouvernance)

| Erreur | Conséquence | Gravité |
|---|---|---|
| **Événement réel classé « donnée fausse » puis auto-supprimé** | Une vraie surtension ou un vrai défaut est masqué | **Critique**. C'est l'erreur à minimiser en priorité. |
| Donnée fausse classée « événement réel » | Action physique inutile ou dangereuse, cible typique d'une attaque FDI | Élevée |
| Fausse accusation de fraude | Préjudice client, juridique, réputation | Élevée (d'où un humain obligatoire) |
| Donnée fausse non détectée | Facturation, prévision ou automatisation corrompues | Moyenne, cumulative |
| Fausse alarme | Fatigue d'alerte, puis *under-trust* | Faible unitairement, élevée en volume |

→ **Principe n°2 [PROPOSÉ] : en cas de doute entre A et C, le système penche vers A et escalade.** Il ne supprime jamais automatiquement un signal corroboré par au moins deux sources indépendantes.

---

## STEP 3 — Scope selection

### 3.1 Critères

1. Alignement avec les stresseurs cités : pics saisonniers, renouvelables, compteurs intelligents, IoT.
2. Disponibilité de données de base publiques ou simulables.
3. **Redondance capteurs**, indispensable pour séparer réel et donnée (STEP 2).
4. Couverture des 4 signaux cités : V, I, PQ, smart-meter.
5. Réalisme des scénarios de falsification.
6. Unité naturelle de « nœud » pour la Noosphere.
7. Complexité au regard du délai.

### 3.2 Comparaison (score 1–5, 5 = meilleur)

| Critère | Microgrid | Factory power line | Smart-metered neighborhood | Simulated grid segment |
|---|---|---|---|---|
| Alignement stresseurs Tunisie | 4 (PV, batterie) | 2 (ni smart meters ni pics résidentiels) | **5** (pic clim estival, PV toiture, compteurs) | 4 |
| Données publiques | 3 | 2 (données industrielles propriétaires) | **4** (profils ménages + feeder test IEEE) | 4 |
| Redondance capteurs | 3 | 2 (peu de points de mesure) | **5** (N compteurs + tête de départ) | 4 |
| Couverture V / I / PQ / SM | 4 | 4 (PQ riche, pas de SM) | 4 (PQ en tête seulement) | 3 |
| Réalisme falsification | 3 | 2 | **5** (fraude compteur bien documentée) | 3 |
| Unité de nœud Noosphere | 5 | 4 | **5** | 3 |
| Complexité (5 = simple) | 2 (contrôle onduleurs/batterie) | 3 | 4 | 4 |
| **Total** | 24 | 19 | **32** | 25 |

### 3.3 Recommandation [PROPOSÉ, DÉCISION À VALIDER PAR L'ÉQUIPE]

> **Un quartier résidentiel à compteurs intelligents, alimenté par un départ basse tension (230/400 V, 50 Hz) d'un poste MT/BT, avec PV en toiture sur une partie des foyers, modélisé comme un segment de réseau simulé.**

C'est un hybride entre *smart-metered neighborhood* et *simulated grid segment* : on revendique explicitement le premier et on assume le second comme méthode.

**Capteurs du nœud :**

| Capteur | Grandeurs | Résolution | Rôle |
|---|---|---|---|
| Analyseur PQ en tête de départ (secondaire du transfo) | V, I, P, Q, PF par phase, fréquence, THD_V, enregistrements d'événements PQ (creux/surtension : profondeur, durée) | 1 min + event records | Référence « vérité réseau » |
| Compteurs intelligents (~55 foyers) | V, I, P, Q, registre d'énergie cumulé, *last gasp* | 15 min (réaliste AMI) | Mesures de bout de ligne |
| Onduleurs PV (~25–40 % des foyers) | P_ac produite | 15 min | Production renouvelable |
| Contexte | Température, irradiance, calendrier (jours fériés, Ramadan) | 1 h | Explique la charge et le PV |
| Métadonnées | Topologie, phase, modèle et classe de précision du compteur, dates de pose et de calibration | statique | Évidence d'attribution |

**Justification :**

- **Les 3 stresseurs du document** se retrouvent dans un seul scope : pic estival lié à la climatisation, PV toiture (type programme PROSOL ELEC, à sourcer), déploiement de compteurs intelligents STEG (à sourcer).
- **La redondance permet l'attribution** : bilan d'énergie (tête ≈ Σ compteurs − Σ PV + pertes), chute de tension cohérente, comparaison entre voisins.
- **La fraude compteur** donne un cas *falsified readings* réaliste et socialement pertinent.
- **Un quartier = un nœud.** Le passage multi-nœuds est naturel : plusieurs quartiers, plus des usines et microgrids hétérogènes.

**Limites assumées (à écrire dans le proposal) :**

- Données RMS à 1 min / 15 min, donc **pas de phénomènes sub-seconde** (transitoires, harmoniques fines). Mitigation : l'analyseur PQ fournit des *event records* (profondeur, durée), comme les analyseurs réels conformes IEEE 1159 / EN 50160.
- Pas de contrôle actif modélisé (pas de batterie ni de régleur en charge) : hors scope Phase 1.

**Alternative de repli :** *Factory power line* si un membre a accès à des données industrielles réelles. Ce serait un vrai atout, mais il faudrait sacrifier la redondance.

---

## STEP 4 — System requirements

### 4.1 Exigences fonctionnelles

| ID | Exigence | Goal | Statut | Phase |
|---|---|---|---|---|
| FR-01 | Ingestion V, I, P/Q/PF, indicateurs PQ, relevés compteurs | G1 | EXIGÉ | P1 |
| FR-02 | Validation des données (schéma, plages, horodatage, manquants) | G1 | PROPOSÉ | P1 |
| FR-03 | Détection : equipment faults, degraded sensors, biased, corrupted/falsified, natural failures | G1 | EXIGÉ | P1 (baseline) → P2 |
| FR-04 | Distinction genuine grid event / data-quality (+ equipment) | G1 | EXIGÉ | P1 (règles) → P2 (ML) |
| FR-05 | Score de confiance par événement signalé | G2 | EXIGÉ | P2 (design P1) |
| FR-06 | Explication en langage clair | G2 | EXIGÉ | P2 (design P1) |
| FR-07 | Journal de décision auditable : détecté, conclu, pourquoi | G2 | EXIGÉ | P2 (schéma P1) |
| FR-08 | Seuils pour actions correctives automatiques | G3 | EXIGÉ | design P1 |
| FR-09 | Situations nécessitant approbation humaine | G3 | EXIGÉ | design P1 |
| FR-10 | Interface opérateur : review, override, approve | G3 | EXIGÉ | P2 (maquette P1 optionnelle) |
| FR-11 | Mécanismes contre over-trust et under-trust | G3 | EXIGÉ | design P1 |
| FR-12 | Design documenté du partage multi-nœuds + vie privée (quoi / local / pourquoi) | G4 | EXIGÉ | P1 |
| FR-13 | Prototype single-node fonctionnel | G4 | EXIGÉ (échéance ambiguë, cf. STEP 16) | P2 |
| FR-14 | Documentation de la génération des anomalies | Datasets | EXIGÉ | P1 |
| FR-15 | Regroupement des alertes en incidents (anti-fatigue) | G3 | PROPOSÉ | P2 |
| FR-16 | Boucle de feedback opérateur → labels → recalibration | G3 | PROPOSÉ | P2 |

### 4.2 Exigences non fonctionnelles : cibles [PROPOSÉ, hypothèses à valider sur simulation]

Le document ne fixe aucune cible. On en propose, pour rendre les objectifs **mesurables**, et on les présente comme des hypothèses.

| ID | Cible | Mesure |
|---|---|---|
| NFR-01 | Recall événementiel ≥ 0,90 (sévérité moyenne/haute), ≥ 0,60 (faible) | Event-level, test set équilibré |
| NFR-02 | Précision événementielle ≥ 0,85 | Test set à prévalence réaliste |
| NFR-03 | ≤ 1 fausse alarme escaladée / nœud / semaine | Charge opérateur |
| NFR-04 | **Taux de mauvaise attribution critique (A → C) ≤ 2 %** | Matrice de confusion |
| NFR-05 | Expected Calibration Error ≤ 0,05 | Reliability diagram |
| NFR-06 | Latence de détection : ≤ 1 intervalle (abrupt) ; drift détecté avant 2 % de Vn | Temps / amplitude à la détection |
| NFR-07 | Latence de traitement ≤ 1 s par nœud et par intervalle (CPU) | Benchmark |
| NFR-08 | 100 % des incidents journalisés avec reason codes, versions, hash des données | Test d'audit |
| NFR-09 | Attribution explicative : hit@3 ≥ 0,80 (le capteur ou la feature injectée est dans le top 3) | Vérité terrain de simulation |
| NFR-10 | Reproductibilité totale : seeds, configs versionnées | Re-génération identique |
| NFR-11 | Aucune donnée brute individuelle ne quitte le nœud | Revue du protocole |

### 4.3 Contraintes

- **Temps** : Phase 1 demain, Phase 2 dans environ 8 semaines.
- **Équipe** : 5 personnes maximum.
- **Calcul** : laptop ou Kaggle (CPU, GPU limité).
- **Données** : aucune donnée réelle labellisée.
- **Langue** : pitch en anglais.

---

## STEP 5 — Data strategy

### 5.1 Sources candidates

| Source | Contenu | Résolution | Usage chez nous | Risque |
|---|---|---|---|---|
| **IEEE PES European LV Test Feeder** | Topologie d'un départ BT réel (55 clients) + profils de charge | 1 min (sur 1 journée) | Topologie, impédances, mapping clients/phases | Profils sur 1 jour seulement |
| **UCI — Individual Household Electric Power Consumption** (Sceaux, 2006–2010) | P, Q, **tension**, **intensité** d'un foyer | 1 min, ~4 ans | Statistiques réalistes V/I, bruit, **vrais manquants (~1,25 %)** | Un seul foyer, climat français |
| **Smart Meters in London** (UKPN Low Carbon London) | ~5 500 foyers | 30 min | Diversité des profils de consommation | Climat de chauffage ; reprofilage nécessaire |
| **PVGIS (JRC, Commission européenne)** | Irradiance et production PV pour des coordonnées tunisiennes | horaire | Profils PV Tunis / Sfax / Tozeur | Lissage horaire ; ajouter de la variabilité nuageuse |
| **Open-Meteo historical (ERA5)** | Température horaire en Tunisie | horaire | Modèle de charge climatisation, canicules | — |
| **STEG / data.gov.tn** | Statistiques agrégées (consommation, pointe, saisonnalité) | annuel / mensuel | **Calibration** de la forme saisonnière | **Disponibilité de séries fines non vérifiée** |
| **pandapower** (Python) / OpenDSS | Calcul de répartition de charge (load flow) | — | Baseline physiquement cohérente | Coût de calcul sur un an à 1 min |

> **Action immédiate** : vérifier les licences (UCI : CC BY 4.0 ; London : licence ouverte UKPN ; PVGIS : libre) et l'existence d'open data STEG exploitable. Ne pas citer de chiffres STEG non sourcés dans le proposal.

### 5.2 Construction de la baseline : deux plans

| | **Plan B — analytique [P1]** | **Plan A — load flow [P2]** |
|---|---|---|
| Principe | Approximation linéaire de chute de tension (LinDistFlow simplifié) : V_i(t) = V_tête(t) − (R_i·P_i + X_i·Q_i)/V_n + ε ; P_tête = Σ P_i − Σ PV_i + pertes(I²R) | Load flow triphasé pandapower sur la topologie IEEE EU LV, série temporelle sur 1 an |
| Cohérence physique | Suffisante pour les tests de cohérence (bilan, chute V–I, voisins) | Complète (déséquilibre, pertes réelles) |
| Coût | Secondes | ~35k load flows à 15 min : minutes à dizaines de minutes ; 1 min sur 1 an : heures |
| Pour qui | Livrable de demain | Prototype Phase 2, test sim-to-sim |

**Modèle de charge tunisianisé [PROPOSÉ] :**
`P_foyer(t) = P_base(t) · s_saison · s_ramadan(t) + P_clim(t)`, avec `P_clim = k_i · max(0, T(t) − T_confort) · 1[foyer équipé]`.

- Les profils de base viennent de UCI ou London, après reprofilage.
- La température vient d'Open-Meteo (Tunis).
- La forme saisonnière est calibrée sur les agrégats STEG s'ils sont disponibles.
- Le PV vient de PVGIS, réparti sur 25–40 % des foyers.

### 5.3 Schéma de données

**`measurements`** (format long, Parquet)

| Champ | Type | Note |
|---|---|---|
| timestamp | datetime UTC ISO-8601 | |
| node_id | str | Quartier ou poste |
| sensor_id | str | |
| sensor_type | enum {head_end, smart_meter, pv_inverter} | |
| phase | enum {A, B, C, 3P} | |
| v_rms | float, V | |
| i_rms | float, A | |
| p_kw, q_kvar, pf | float | |
| freq_hz, thd_v_pct | float | Tête uniquement |
| energy_kwh_cum | float | Compteurs : registre monotone |
| device_flag | int | Flags remontés par l'équipement (last gasp…) |

**`events`** (vérité terrain événementielle) : anomaly_id, class {GRID_EVENT, EQUIPMENT_FAULT, DATA_QUALITY}, type, subtype, affected_sensors, start, end, severity {low, medium, high}, params (JSON), seed, generator_version.

**`labels`** (vérité terrain ponctuelle) : timestamp, sensor_id, is_anomalous, anomaly_id.

**`sensor_metadata`** : sensor_id, bus_id, phase, model, accuracy_class (ex. classe 1 / 0.5S), install_date, last_calibration_date.

**`context`** : timestamp, temperature_c, ghi_wm2, is_holiday, is_ramadan.

**`topology`** : graphe bus/lignes, R/X.

### 5.4 Résolution temporelle et horizon

- Simulation interne à 1 min, puis agrégation à 15 min pour les compteurs (réalisme AMI). La tête reste à 1 min, avec des *event records* PQ.
- **Horizon : 1 an**, pour couvrir le pic estival, le Ramadan, le PV printanier (risque de surtension) et l'hiver.

### 5.5 Validation des données

Outils : pandera ou Great Expectations.

- **Contrôles** : schéma, unicité et régularité des timestamps, plages physiques (V ∈ [0 ; 300] V, |PF| ≤ 1), monotonicité du registre d'énergie, cohérence des unités.
- **Règle clé [PROPOSÉ] : un échec de validation n'est pas une donnée supprimée, c'est une évidence.** Il alimente la détection sous forme de reason code.

### 5.6 Preprocessing

| Sujet | Choix | Alternative rejetée et pourquoi |
|---|---|---|
| Valeurs manquantes | **Ne pas imputer avant la détection.** Indicateurs de manque comme features. Interpolation des trous ≤ 2 pas uniquement pour calculer les features. Trous longs masqués. | Imputation aveugle : elle efface le signal, car un manque *pendant une coupure* est une information (manque MNAR). |
| Imputation pour l'aval | Estimation par « capteur virtuel » (voisins + physique), **toujours flaggée** | Forward-fill : invente une valeur stable, dangereux |
| Bruit | Données brutes conservées ; lissage (médiane glissante) seulement dans certaines features | Lisser en amont efface les pics |
| Normalisation | **Tension en per-unit (V/230)** : physique, transférable entre nœuds (utile pour la Noosphere). Puissances par robust scaling (médiane/IQR) ajusté sur le train seulement. | z-score global : sensible aux outliers |
| Saisonnalité | Profil attendu par (heure, type de jour, saison) ou décomposition STL ; les détecteurs statistiques travaillent sur les résidus | Données brutes : le pic estival serait vu comme une anomalie |
| Multi-résolution | Agrégation de la tête à 15 min pour les contrôles croisés ; 1 min conservée pour les événements rapides | — |

### 5.7 Features

Fenêtres **multi-échelles** : la dérive et le pic vivent à des échelles différentes.

- Courte : 1 h (abrupt)
- Moyenne : 24 h (forme journalière)
- Longue : 7–14 jours (drift, biais)

| Famille | Exemples | Cible principale |
|---|---|---|
| Par capteur | Valeur pu, résidu vs profil attendu, moyenne et écart-type glissants, taux de variation, longueur de plateau (variance nulle), taux de manquants, EWMA, statistique CUSUM | Spikes, stuck, drift, bruit |
| **Capteur virtuel** | Résidu `y_i − ŷ_i`, avec ŷ_i prédit à partir de la tête, de la médiane des voisins et du courant propre (physique : V_i ≈ V_tête − Z_i·I_i) | **Biais, drift, falsification** |
| **Spatiales** | Écart à la médiane du départ, corrélation glissante avec les voisins, **étendue spatiale** (fraction de capteurs anormaux au même instant) | **Séparation A / C** |
| **Physiques** | Résidu P vs V·I·PF, **résidu de bilan d'énergie** du départ, pente V–I (impédance apparente), registre vs ∫P | Falsification, gain, mauvais contact |
| Contexte | Heure, type de jour, Ramadan, température, irradiance, PV attendu | Expliquer pics et surtensions réels |
| PQ (tête) | Conformité EN 50160 (±10 % Vn), déséquilibre, THD, événements creux/surtension | Événements réseau |

### 5.8 Labels

- Hiérarchiques : **classe → type → sous-type → sévérité**, aux niveaux point **et** événement.
- Scénarios **ambigus** volontaires (STEP 6.4) : la vérité terrain est connue, mais la sortie attendue est « escalader ».

### 5.9 Découpage train / validation / test

| Choix | Justification |
|---|---|
| **Split temporel par blocs avec embargo** : dans chaque mois, semaines 1–2 en train, semaine 3 en validation, semaine 4 en test, avec 1 jour d'embargo entre blocs | Couvre toutes les saisons dans chaque split (un split Jan–Août / Sept–Déc priverait le test du pic estival) sans fuite temporelle |
| **Seeds d'injection distinctes** entre train et test | Pas de mémorisation des instances |
| **Sous-types tenus à l'écart** (ex. fraude h6 jamais vue en entraînement) | Mesure la généralisation et la nouveauté |
| **Nœud tenu à l'écart** (P2) | Mesure le transfert, utile pour la Noosphere |
| **Contamination réaliste (1–2 %)** du train non supervisé | Plus honnête qu'un train parfaitement propre |
| **Deux jeux de test** : équilibré (recall par type) et prévalence réaliste (précision, charge opérateur) | La précision dépend de la prévalence |

---

## STEP 6 — Anomaly taxonomy & simulation plan

Notation : x(t) valeur vraie, y(t) valeur mesurée, t₀ début, d durée, Vn = 230 V, 1[·] indicatrice.

### 6.1 Correspondance avec la liste du document

| Liste [EXIGÉ] | Nos types |
|---|---|
| Genuine grid event (surge, outage) | A1 creux, A2 surtension PV, A3 coupure, A4 surcharge canicule |
| Equipment faults | B1 panne/déclenchement onduleur PV |
| Natural equipment failures | B2 dégradation de connexion, B3 vieillissement du transformateur / pertes croissantes |
| Degraded sensors | C4 figé, C5 bruit croissant |
| Biased readings | C1 drift, C2 biais constant, C3 erreur de gain |
| Corrupted readings | C6 spikes/corruption, C7 trous/communication, C8 désynchronisation |
| Falsified readings | C9 fraude (sous-déclaration), C10 injection de fausses données / replay |

> Interprétation [PROPOSÉ] : *equipment fault* = défaillance abrupte ; *natural equipment failure* = dégradation progressive (vieillissement). À confirmer.

### 6.2 Fiches d'anomalies

Taux et paramètres = **hypothèses de simulation**, à documenter dans `configs/anomalies.yaml`.

#### Classe A — GRID_EVENT (réel, étendu)

**A1 — Creux de tension (origine MT)**

- **Cause** : défaut sur le réseau MT, démarrage de gros moteurs en amont.
- **Modèle** : V_tête(t) ← V_tête(t)·(1 − δ) sur [t₀, t₀+d], propagé à tout le départ. Les courants suivent un modèle de charge ZIP, donc tout reste physiquement cohérent.
- **Variables** : V de tous les capteurs, I et P (via ZIP), event record PQ.
- **Sévérité** : low δ = 0,10–0,15 · med 0,2–0,4 · high 0,5–0,7.
- **Durée** : 1–5 min visibles en RMS 1 min (les creux plus courts sont seulement dans l'event record).
- **Probabilité** : 1–3 / mois (hypothèse).
- **Détection attendue** : étendue spatiale élevée (≥ 80 % des compteurs), cohérence tête–compteurs, onset abrupt, résidu du capteur virtuel faible (ŷ chute aussi).
- **Explication attendue** : « Chute simultanée de 23 % de la tension au transformateur et sur 52/55 compteurs ; cohérente physiquement → événement réseau réel (creux d'origine amont). »

**A2 — Surtension due au PV (flux inverse)**

- **Cause** : midi ensoleillé, faible charge (printemps, week-end).
- **Modèle** : émerge naturellement du modèle de réseau avec forte pénétration PV. V en bout de ligne > 1,10 pu (253 V, limite EN 50160).
- **Sévérité** : 1,06–1,08 pu · 1,08–1,10 · > 1,10.
- **Durée** : heures, corrélée à l'irradiance.
- **Détection attendue** : règle EN 50160, P_tête < 0 (flux inverse), forte irradiance, gradient de tension le long du départ.
- **Explication attendue** : « Tension > 253 V sur les compteurs de fin de départ, flux inverse de 18 kW au transformateur, irradiance 950 W/m² → surtension réelle d'origine PV. »
- **Intérêt** : **test négatif**. Statistiquement inhabituel, mais réel, donc à ne surtout pas classer en biais capteur.

**A3 — Coupure**

- **Modèle** : V, I → 0 en aval ; les compteurs émettent un *last gasp* puis deviennent muets ; la tête lit V ≈ 0 (coupure totale) ou normal (fusible de branche).
- **Sévérité** : étendue (branche ou départ) × durée (5 min – 4 h).
- **Détection attendue** : silence simultané + *last gasp* + état de la tête.
- **Ambiguïté volontaire avec C7** (coupure de communication).

**A4 — Pic de charge / surcharge en canicule**

- **Modèle** : température +6 à +10 °C sur 3–5 jours, donc P_clim augmente, le transformateur se charge et la tension chute en bout de ligne.
- **Sévérité** : taux de charge du transformateur 90–100 % · 100–120 % · > 120 %.
- **Détection attendue** : charge élevée **expliquée par le contexte** (température), donc réel. Risque actif, donc escalade.
- **Intérêt** : test négatif réaliste (contexte tunisien estival).

#### Classe B — EQUIPMENT_FAULT (réel, localisé)

**B1 — Panne / déclenchement d'onduleur PV**

- **Modèle** : PV_P(t) = 0 sur [t₀, t₀+d] malgré une irradiance élevée. Le compteur net du foyer augmente d'autant, ce qui est cohérent.
- **Variantes** : déclenchement anti-îlotage de quelques minutes pendant A2 (couplage A2→B1 réaliste) ; panne durable de plusieurs jours.
- **Détection attendue** : résidu de performance PV (produit / attendu via irradiance) + cohérence avec le compteur net.
- **Contraste** : si le PV lit 0 mais que le compteur net montre toujours de l'injection, c'est C, pas B.

**B2 — Mauvais contact / connexion haute impédance (dégradation naturelle)**

- **Modèle** : R_s(t) = R₀·(1 + γ·(t − t₀)) puis V_i = V_bus − R_s·I_i, donc les creux de tension sont corrélés au **propre courant** du client et s'aggravent dans le temps (+ papillotement intermittent optionnel).
- **Sévérité** : chute à charge de pointe de 2 % · 5 % · 10 %.
- **Durée** : semaines.
- **Détection attendue** : la pente V–I (impédance apparente) augmente ; les voisins ne sont pas affectés ; la relation reste physiquement cohérente. Un biais capteur, lui, ne serait **pas** corrélé à I.
- **Explication attendue** : « L'impédance apparente du branchement M17 a triplé en 3 semaines ; ses creux de tension suivent sa propre consommation (r = 0,92) et pas celle des voisins → probable mauvais contact (risque d'échauffement). »

**B3 — Vieillissement du transformateur / pertes techniques croissantes**

- **Modèle** : pertes(t) = l₀ + λ·(t − t₀), proportionnelles à I² ; elles apparaissent dans le résidu de bilan d'énergie.
- **Ambiguïté volontaire avec C9** (fraude) : les deux augmentent le résidu de bilan. Discriminant : **les pertes techniques suivent (Σ P)²** (quadratiques en charge totale), **la fraude suit le profil d'un client**. Régression du résidu sur ces deux explications.

#### Classe C — DATA_QUALITY (la mesure ment)

**C1 — Dérive capteur (*sensor drift*)**

- **Cause** : vieillissement électronique, température.
- **Modèle** : additif y = x + β·(t − t₀)·1[t ≥ t₀], ou multiplicatif y = x·(1 + ρ·(t − t₀)), plafonné à ±5 %.
- **Paramètres** : drift_rate ρ — low 0,02 %/jour · med 0,1 %/jour · high 0,5 %/jour ; start_time ; duration (semaines à mois) ; signe.
- **Variables** : V (diviseur de tension) ou I (TC).
- **Comportement attendu** : le score d'anomalie monte **progressivement**. La métrique clé est l'amplitude de la dérive au moment de la détection.
- **Détection attendue** : CUSUM / Page-Hinkley sur le résidu du capteur virtuel. **Isolation Forest et autoencoder détectent mal la dérive lente**, et un modèle réentraîné sur des données qui dérivent apprend la dérive comme normale. Il faut donc exclure les capteurs suspects du réentraînement.
- **Explication attendue** : « La tension de M08 s'écarte progressivement de l'estimation par voisins : +0,9 % en 12 jours, tendance linéaire (R² = 0,95), non corrélée à la charge ni à la météo ; voisins stables → dérive capteur probable, recalibration recommandée. »

**C2 — Biais constant (mauvaise calibration)**

- **Modèle** : y = x + b, avec un échelon à t₀ (souvent une date de maintenance).
- **Sévérité** : b = ±0,5 % Vn (≈ 1,2 V, **dans le bruit et dans la bande EN 50160**, donc difficile) · ±1,5 % · ±4 %.
- **Détection attendue** : point de rupture (*changepoint*) dans le résidu vs voisins, **aligné avec une date de métadonnées**.

**C3 — Erreur de gain / d'échelle (mauvais rapport de TC, erreur d'unité)**

- **Modèle** : y = g·x, avec g ∈ {0,95 / 1,05 ; 0,8 / 1,2 ; 0,5 / 2} ; cas extrême ×1000 (W ↔ kW).
- **Détection attendue** : P ≠ V·I·PF si un seul canal est faussé ; résidu de bilan ; ratio aux voisins.

**C4 — Valeur figée (*stuck*)**

- **Modèle** : y(t) = x(t₀) sur [t₀, t₀+d], avec d = 1 h · 6 h · 3 jours.
- **Détection attendue** : règle de longueur de plateau (variance nulle) pendant que les voisins varient.
- **Explication attendue** : « Lecture inchangée (230,4 V) sur 37 intervalles consécutifs alors que les voisins varient de ±3 V. »

**C5 — Bruit croissant (capteur dégradé)**

- **Modèle** : y = x + ε(t), avec ε ~ N(0, σ(t)²) et σ(t) = σ₀·(1 + κ·(t − t₀)), jusqu'à ×3 · ×5 · ×10.
- **Détection attendue** : écart-type glissant du résidu vs voisins.

**C6 — Spikes / corruption**

- **Modèle** : impulsions y(t_k) = x(t_k) + A_k ; bit-flip ; inversion de signe ; valeurs physiquement impossibles.
- **Variante difficile** : A_k ≈ 3σ (plausible).
- **Détection attendue** : règles de plage et de taux de variation, robust z-score. Un pic de tension non vu par les voisins est physiquement improbable.

**C7 — Trous / perte de communication**

- **Modèle** : MCAR (Bernoulli p = 0,5–2 %) ; rafales (modèle de Gilbert-Elliott, chaîne de Markov à 2 états) ; panne de concentrateur (tous les compteurs muets, tête normale).
- **Discriminant vs A3** : tension normale en tête, pas de *last gasp*, et les registres d'énergie montrent ensuite que la consommation a continué (*backfill*).

**C8 — Désynchronisation d'horodatage**

- **Modèle** : y(t) = x(t − τ), avec τ = 15 min · 1 h ; ou dérive d'horloge ε·t.
- **Détection attendue** : corrélation croisée décalée avec voisins et tête (le pic du soir est décalé).

**C9 — Falsification : fraude / sous-déclaration**

Modèles d'attaque standards de la littérature (Jokar et al., IEEE Trans. Smart Grid, 2016) :

| Sous-type | Modèle |
|---|---|
| h1 | y = α·x, avec α ∈ [0,2 ; 0,8] |
| h2 | y = 0 sur un intervalle (ex. la nuit) |
| h3 | y = α_t·x, α_t aléatoire par intervalle |
| h4 | y = moyenne(x) (profil plat) |
| h5 | y = α_t·moyenne(x) |
| h6 | journée inversée (déplacement vers les heures creuses) |

- **Sévérité** : α = 0,8 (20 % volé) · 0,5 · 0,2.
- **Durée** : persistante (semaines).
- **Détection attendue** :
  1. Apparition d'un résidu de bilan d'énergie corrélé au profil **réel** du client.
  2. Rupture du niveau de consommation non expliquée par la météo.
  3. **Incohérence physique V–I** : la tension au bus du client chute comme s'il consommait beaucoup, alors que son compteur déclare peu. C'est une évidence élégante et explicable.
- **Explication** : vocabulaire prudent (« anomalie compatible avec une sous-déclaration »), **jamais « fraude »**. Humain obligatoire.

**C10 — Falsification : injection de fausses données (FDI) / replay**

- **FDI** : y_V_tête = x + a, conçu pour simuler une surtension (pousser à écrêter le PV) ou masquer une surcharge. Variante furtive : quelques compteurs sont aussi modifiés de façon cohérente.
- **Replay** : y(t) = x(t − 24 h) ou x(t − 7 j), pour masquer un événement réel.
- **Détection attendue** : replay = répétition (quasi) exacte (autocorrélation ≈ 1 au décalage d'un jour) + incohérence avec la météo du jour ; FDI = incohérence tête vs compteurs.
- **Limite à assumer honnêtement** : une FDI furtive qui corrompt de nombreux capteurs de manière cohérente est très difficile à détecter. On le dit dans le proposal.

### 6.3 Règles pour éviter les anomalies trop faciles [PROPOSÉ]

1. Sévérités basses **dans les plages normales**, à l'intérieur de la bande EN 50160 (±10 %).
2. Onsets placés **pendant la variabilité naturelle** : pic estival, rampes PV, décalage du pic du soir pendant le Ramadan.
3. Onsets progressifs (rampes) et pas seulement des échelons.
4. Bruit réaliste selon la classe de précision des compteurs.
5. Contamination du train.
6. **Anomalies simultanées**.
7. Événements réels générés via le modèle physique : tout bouge ensemble, comme en réalité.
8. **Injection en aveugle** : un membre configure le test set avec une seed cachée aux personnes qui développent la détection.

### 6.4 Scénarios ambigus volontaires (sortie attendue : escalade)

| ID | Scénario | Hypothèses concurrentes |
|---|---|---|
| AMB-1 | Compteurs muets, pas de données de la tête | Coupure (A3) vs panne de communication (C7) |
| AMB-2 | Résidu de bilan qui croît lentement | Pertes techniques (B3) vs fraude (C9) |
| AMB-3 | Canicule + dérive simultanée d'un compteur | A4 + C1 superposés |
| AMB-4 | Biais de 0,5 % dans le bruit | C2 vs normal |
| AMB-5 | Surtension en tête alors que la tension des compteurs est normale | A2 vs biais de la tête (C2) vs FDI (C10) |

### 6.5 Documentation de la génération = configuration [PROPOSÉ]

Chaque anomalie est une entrée de `configs/anomalies.yaml` (type, modèle, paramètres par sévérité, taux, seed). Le générateur produit :

- `events.csv` (vérité terrain) ;
- un **catalogue auto-généré** `docs/anomaly-catalog.md` ;
- un hash du dataset.

La **documentation exigée** est ainsi exactement le code exécuté : aucune divergence possible, reproductible.

---

## STEP 7 — ML / model strategy

### 7.1 Architecture de détection en 3 couches (et non « un modèle »)

1. **Couche 1 — Règles et physique (déterministe)** : plages, taux de variation, plateau, manquants, monotonicité du registre, limites EN 50160, P = V·I·PF, bilan d'énergie, pente V–I. → **reason codes** natifs.
2. **Couche 2 — Détecteurs (scores)** :
   - **2a. Statistique par capteur** sur le résidu du **capteur virtuel** : robust z-score (médiane/MAD), EWMA, **CUSUM / Page-Hinkley** (dérive).
   - **2b. ML multivarié non supervisé** : Isolation Forest (candidat principal) ; One-Class SVM et autoencoder comme challengers.
3. **Couche 3 — Attribution** : le vecteur d'évidence (étendue spatiale, résidus physiques, forme temporelle, contexte, métadonnées) donne la classe A/B/C et le sous-type, via un modèle **interprétable**.

### 7.2 Le capteur virtuel, composant clé [PROPOSÉ]

Pour chaque tension de compteur : `ŷ_i(t) = f(V_tête(t), médiane des V voisins(t), I_i(t))`.

- **Version P1** : régression linéaire par compteur. Le coefficient sur I_i **est** l'impédance apparente, donc il est interprétable physiquement et sert directement à détecter B2.
- **Version P2** : LightGBM si le linéaire ne suffit pas.

Propriété cruciale : **pendant un vrai creux, ŷ chute aussi** (la tête et les voisins chutent). Le résidu reste petit et ne crie pas « capteur faux ». Pendant un biais capteur, ŷ ne bouge pas et le résidu monte. **La séparation A/C émerge de la construction.**

Robustesse : médiane des voisins (un seul voisin corrompu ne fausse pas l'estimation) et exclusion des capteurs déjà suspects.

### 7.3 Comparaison des familles de détecteurs

| Méthode | Détecte bien | Faible sur | Explicabilité | Coût | Rôle / Phase |
|---|---|---|---|---|---|
| Règles / seuils | Violations évidentes, impossibilités physiques | Anomalies subtiles ou nouvelles | Parfaite | ~0 | Garde-fou + reason codes · **P1** |
| Robust z / résidu saisonnier | Spikes, biais, changements de niveau | Interactions multivariées | Élevée | ~0 | **P1** |
| CUSUM / EWMA / Page-Hinkley | **Dérive, petits décalages persistants** | Réglage (k, h) | Élevée (tendance) | ~0 | **P1, indispensable** |
| Capteur virtuel (régression) | Biais, gain, drift, fraude (avec redondance) | Capteurs sans redondance | Élevée (attendu vs observé) | Faible | **P1, cœur** |
| **Isolation Forest** | Outliers multivariés sur fenêtres | Dérive lente, anomalies contextuelles si les features ne sont pas contextuelles ; score ≠ probabilité | SHAP TreeExplainer (exact, rapide) | Faible | **P1, baseline ML principale** |
| One-Class SVM | Frontières lisses sur peu de données | Passage à l'échelle (O(n²) et plus), réglage ν/γ ; KernelSHAP lent | Faible | Moyen–élevé | P1/P2 en comparaison uniquement, probablement rejeté |
| LOF | Densité locale | Passage à l'échelle | Moyenne | Moyen | Optionnel |
| Autoencoder (dense sur fenêtres, LSTM-AE, CNN1D-AE) | Motifs temporels multivariés non linéaires | Peut reconstruire les anomalies ; dérive ; réglage | Erreur de reconstruction par feature (naturelle) | Moyen (GPU optionnel) | **P2, challenger** |
| Deep TS (TCN, Transformers d'anomalie) | Revendications SOTA | Évaluations contestées (point-adjust), coût, faible explicabilité | Faible | Élevé | **FUTUR**, seulement si l'AE révèle un écart |
| GNN sur la topologie | Exploite le graphe du réseau | Données et complexité | Faible–moyenne | Élevé | **FUTUR** |

### 7.4 Modèle d'attribution (classe A/B/C)

| Option | Avantages | Inconvénients | Phase |
|---|---|---|---|
| Arbre de règles écrit à la main | Transparent, aucune donnée nécessaire | Fragile quand les évidences interagissent | **P1 (baseline)** |
| Arbre de décision peu profond appris | Lisible | Instable, moins précis | P2, comparaison |
| **EBM (Explainable Boosting Machine, InterpretML)** | Glass-box : contributions exactes par feature, précision proche du boosting | Interactions limitées | **P2, candidat préféré** |
| LightGBM + TreeSHAP | Précis | Explication post-hoc | P2, candidat |

**Risque principal** : un classifieur supervisé entraîné sur **nos** anomalies simulées apprend les artefacts du simulateur.

**Mitigations :**

- Features d'évidence **génériques et physiques** (étendue spatiale, résidus physiques, forme d'onset) plutôt que signaux bruts.
- Test sur sous-types tenus à l'écart.
- **Test sim-to-sim** : entraînement sur le Plan B, test sur le Plan A.
- La couche 2 non supervisée reste active pour la nouveauté.

### 7.5 Échelle expérimentale et règle de sélection

```
L0 Règles + physique  →  L1 Statistique + capteur virtuel + CUSUM  →  L2 + Isolation Forest
   →  L3 One-Class SVM (comparaison)  →  L4 Autoencoder (challenger)  →  [L5 Deep TS si justifié]
```

Chaque niveau doit **battre le précédent** sur des critères fixés à l'avance.

**Règle de sélection [PROPOSÉ] :**

1. **Gates éliminatoires** : recall sur la classe A ≥ cible, mauvaise attribution critique ≤ 2 %, latence ≤ 1 s.
2. Parmi les modèles qui passent : **choisir le plus simple dont le F1 événementiel est à moins de 2 points du meilleur** (principe de parcimonie, défendable devant un jury).
3. Départager par explicabilité, puis calibration, puis coût.

Les hyperparamètres (contamination d'IF, k et h de CUSUM, seuils) sont choisis sur la **validation** par une fonction de coût pondérée (STEP 9), pas devinés.

**Hypothèse de design final** : Règles + capteur virtuel + CUSUM + IF (ensemble) → attribution EBM → calibration isotonique → ensembles conformes. AE en challenger.

---

## STEP 8 — Explainability & confidence strategy

### 8.1 Trois scores distincts, souvent confondus

| Score | Question | Calcul [PROPOSÉ] |
|---|---|---|
| **anomaly_score** ∈ [0, 1] | À quel point c'est inhabituel ? | Percentile empirique de chaque détecteur sur la distribution normale de validation ; ensemble = max par famille, en enregistrant la famille qui a déclenché |
| **Probabilités de classe** p(A), p(B), p(C) | De quoi s'agit-il ? | Sortie du modèle d'attribution, **calibrée** (isotonique sur validation) |
| **confidence** | À quel point se fier au verdict ? | **P1** : probabilité calibrée max + **indice de suffisance d'évidence** (complétude des données, nombre de sources indépendantes qui corroborent) + flag d'ambiguïté (marge top-1/top-2 < 0,2). **P2** : *conformal prediction* (split conformal) : ensemble de prédiction à couverture garantie 1 − α ; {A} = sûr, {A, C} = ambigu, donc humain. |

On évite toute formule ad hoc du type « confiance = produit de trois facteurs » : elle serait non vérifiable. La confiance doit être **mesurablement calibrée** (ECE), sinon elle encourage l'over-trust.

On distingue deux incertitudes :

- **aléatoire** : données bruitées ou manquantes, à résoudre par plus de données ;
- **épistémique** : motif jamais vu, détectable quand l'anomaly score est élevé mais l'attribution incertaine, ou par une mesure hors distribution. Le cas épistémique est tagué **« NOVEL »**, escaladé, et devient candidat au partage Noosphere.

### 8.2 Pyramide d'explication (de l'opérateur pressé à l'auditeur)

1. **Verdict (1 ligne)** : « Problème de donnée — dérive probable du capteur de tension M08 (confiance 0,87). »
2. **Reason codes (2–4)** : règle, valeur mesurée, seuil.
3. **Évidence** : contributions (EBM / SHAP) **regroupées par famille sémantique** (spatial, physique, temporel, contexte) ; graphe observé vs attendu ; comparaison aux voisins ; onset.
4. **Contre-factuel léger** : « Aurait été classé événement réseau si ≥ 30 % des voisins montraient le même écart. »
5. **Données brutes et audit** : versions des modèles et de la policy, hash des données d'entrée.

### 8.3 Catalogue de reason codes (extrait)

| Code | Signification | Oriente vers |
|---|---|---|
| RC-GE-01 | Étendue spatiale ≥ X % des capteurs du départ | A |
| RC-GE-02 | Cohérent avec la tête de départ | A |
| RC-GE-03 | Expliqué par le contexte (température, irradiance) | A |
| RC-EQ-01 | Impédance apparente V–I en hausse, corrélée à la charge propre | B |
| RC-EQ-02 | PV < attendu sous forte irradiance, compteur net cohérent | B |
| RC-DQ-01 | Résidu vs capteur virtuel > seuil | C |
| RC-DQ-02 | Tendance linéaire du résidu (CUSUM) | C (drift) |
| RC-DQ-03 | Variance nulle sur N intervalles | C (stuck) |
| RC-DQ-04 | P ≠ V·I·PF au-delà de la tolérance | C |
| RC-DQ-05 | Résidu de bilan d'énergie > seuil, corrélé à un client | C (falsification) |
| RC-DQ-06 | Décalage temporel détecté (corrélation croisée) | C |
| RC-DQ-07 | Répétition quasi exacte d'une période passée | C (replay) |
| RC-DQ-08 | Motif de manquants sans *last gasp* et tête normale | C (communication) |
| RC-MD-01 | Rupture alignée sur une date de maintenance ou calibration | C (biais) |

### 8.4 Méthodes XAI comparées

| Méthode | Pour | Contre | Décision |
|---|---|---|---|
| **Reason codes rule-backed** | Langage natif de l'opérateur, vérifiable, physique | Couvre seulement les règles prévues | **USE, primaire, P1** |
| **EBM** (glass-box) | Contributions exactes, fonctions de forme auditables | Modèle contraint | **USE, attribution P2** |
| **TreeSHAP** (IF, LightGBM) | Exact et rapide pour les arbres ; cohérent | Explique le modèle, pas le monde ; partage l'attribution entre features corrélées | **USE**, avec agrégation par groupes de features |
| KernelSHAP | Agnostique au modèle | Lent | Seulement pour OCSVM / AE en comparaison |
| **LIME** | Simple | **Instable d'une exécution à l'autre** (Alvarez-Melis & Jaakkola, 2018), ce qui nuit à l'auditabilité | **Expérience comparative P2 uniquement** ; pas en production |
| Erreur de reconstruction AE par feature | Naturelle | Seulement pour l'AE | Si l'AE est retenu |
| Explications temporelles (onset, tendance, comparaison de fenêtres) | Indispensables pour les séries temporelles | — | **USE** |

### 8.5 Langage clair

- **Templates déterministes** par (classe, sous-type), remplis avec les valeurs mesurées.
- Multilingue FR / EN / AR à faible coût [PROPOSÉ].
- Zéro hallucination possible.
- Le LLM est optionnel en P2 (STEP 11).

### 8.6 Journal de décision / audit trail

Une entrée JSON par incident et par décision :

```
event_id, created_at, node_id, window_start/end, sensors[], input_data_hash,
pipeline_version, model_versions{}, anomaly_score, class_probs{}, conformal_set,
confidence, evidence_sufficiency, reason_codes[], explanation_text,
policy_version, policy_rule_id, tier, auto_action, action_status,
operator_id, operator_decision{approve|reject|override|escalate}, operator_reason,
decision_latency_s, final_label, prev_hash, entry_hash
```

- **Chaînage par hash** (chaque entrée contient le hash de la précédente) : journal **tamper-evident**.
- P1 : JSONL / SQLite. P2 : PostgreSQL en ajout seul + export WORM.
- Le journal répond littéralement à l'exigence *what was detected, concluded and why*. Il fournit aussi la base de l'**accountability** (STEP 9.4).

### 8.7 Mesurer la qualité des explications (métrique exigée au barème)

| Mesure | Méthode | Possible grâce à |
|---|---|---|
| **Exactitude d'attribution hit@1 / hit@3** | Le capteur ou la famille de features injectée est-il en tête des contributions ? | Vérité terrain de simulation |
| Cohérence verdict ↔ reason codes | Les codes soutiennent-ils la classe annoncée ? | Règles |
| Stabilité | Corrélation de rang des attributions sous bootstrap ou petites perturbations | — |
| Fidélité | Test de suppression : retirer les top features fait-il chuter le score ? | — |
| **Étude humaine** (P2, 5–10 participants : membres PES/IES, ingénieurs) | Tâche « décider l'action à partir de la fiche incident » : exactitude, temps, note 1–5. **On insère volontairement des verdicts IA faux** pour mesurer l'over-trust (les participants les rejettent-ils ?). | — |

---

## STEP 9 — Human-AI governance

### 9.1 Principe d'autonomie [PROPOSÉ]

> **L'autonomie de l'IA est bornée par cinq facteurs : la réversibilité, l'impact (blast radius), la confiance calibrée, la nouveauté, et les conséquences juridiques ou client.**
> L'IA n'agit seule que sur des **actions réversibles portant sur la donnée**. Elle n'agit **jamais** seule sur le réseau physique : elle recommande, l'humain ou le SCADA agit.

Notre interprétation des *automatic corrective actions* exigées est donc la correction de la **donnée**. On l'écrit explicitement dans le proposal (cf. STEP 16).

**Catalogue d'actions :**

| Niveau | Actions | Autonomie |
|---|---|---|
| Donnée (réversible) | Marquer suspect · mettre en quarantaine vis-à-vis de l'aval (facturation, prévision, contrôle) · substituer l'estimation du capteur virtuel (flaggée) · baisser le poids de confiance du capteur · ouvrir un ticket de maintenance basse priorité · demander une relecture du compteur | Automatique possible (T0/T1) |
| Opérationnel | Envoyer une équipe terrain · visite de recalibration · notifier le client · ouvrir une enquête fraude · recommander écrêtage PV / changement de prise / report de charge · incident cybersécurité | Approbation humaine (T2) |
| Urgence | Coupure, surtension > 1,1 pu, surcharge > 120 % | Alerte immédiate (T3) ; l'IA fournit seulement le contexte |

### 9.2 Matrice d'escalade

Seuils initiaux à optimiser sur la validation.

| # | Condition | Tier | Action IA | Implication humaine | Explication affichée |
|---|---|---|---|---|---|
| 1 | C, confiance ≥ 0,90, capteur unique, transitoire (spike, trou court), impact faible | **T0 Auto** | Quarantaine + imputation + log | Aucune ; digest quotidien ; **5 % d'échantillon audité au hasard** | Reason code + valeur imputée |
| 2 | C, confiance ≥ 0,80, persistant (drift, biais, stuck), capteur unique | **T1 Auto + revue** | Quarantaine réversible + brouillon de ticket | Revue sous 24 h ; annulation en 1 clic | Tendance, voisins, date de début |
| 3 | Suspicion C, **mais corroborée par ≥ 2 sources indépendantes** | **T2** | **Aucune suppression** | Approbation requise | Conflit d'évidences affiché |
| 4 | A, quelle que soit la confiance | **T2 / T3** | Alerte + procédure recommandée ; **jamais de suppression** | L'humain décide de l'action ; T3 si sévérité haute | Étendue, cohérence physique, contexte |
| 5 | B (équipement) | **T2** | Brouillon d'ordre de travail avec évidences | Approbation de l'intervention ; priorité haute si sécurité (B2) | Impédance apparente, tendance |
| 6 | C9 suspicion de sous-déclaration | **T2 obligatoire, quelle que soit la confiance** | Dossier d'évidence préservé ; formulation prudente | Décision humaine (juridique, client) | Bilan, incohérence V–I, rupture |
| 7 | C10 suspicion FDI / replay | **T3** | Quarantaine du flux suspect (réversible) ; gel des actions automatiques qui en dépendent | Équipe sécurité + opérateur | Répétition, incohérence tête/compteurs |
| 8 | Ambigu (ensemble conforme > 1 classe, ou marge < 0,2) | **T2** | Hypothèses classées + **évidence qui permettrait de trancher** | Décision humaine | Les deux hypothèses |
| 9 | NOVEL (score élevé, attribution incertaine, hors distribution) | **T2** | Tag « novel » ; candidat au label et au partage | Décision + labellisation | Pourquoi c'est inédit |
| 10 | Évidence insuffisante (complétude < 70 %) | **T1** | Flag « évidence insuffisante » seulement | Revue | Données manquantes |
| 11 | Override opérateur, à tout moment | **T3** | Exécution de la décision humaine | **Raison obligatoire** ; devient un label | — |
| 12 | Panne pipeline / modèle, dérive des données détectée | **Mode dégradé** | **Bascule en mode règles seules** ; tout incident non trivial va à l'humain | Alerte MLOps | État du système |

**Principe de sûreté** : *fail-safe = escalader, jamais échouer en silence.*

**Fixer les seuils [PROPOSÉ]** : minimiser `coût attendu = Σ C(erreur) × fréquence`, sous contrainte de charge opérateur (≤ N escalades / jour). Matrice de coûts illustrative (relatifs, à discuter) :

| Erreur | Coût relatif |
|---|---|
| A manqué | 100 |
| A auto-supprimé comme C | 200 |
| C auto-traité à tort | 50 |
| Fausse alarme escaladée | 5 |
| Fausse suspicion de fraude présentée | 100 |

**Policy-as-code** : `configs/policy.yaml`, versionné. Toute modification requiert une validation humaine (gouvernance).

### 9.3 Over-trust et under-trust

| Risque | Mécanismes [PROPOSÉ] |
|---|---|
| **Over-trust** (biais d'automatisation) | Confiance calibrée affichée avec son incertitude · évidence affichée **à côté** du verdict, jamais un verdict nu · audit aléatoire des T0 · **détection du « tampon automatique »** (taux d'approbation > 98 % avec temps de décision < 3 s, donc alerte superviseur) · justification obligatoire pour approuver une recommandation à faible confiance · aucune action irréversible automatique · étude humaine avec verdicts faux insérés (8.7) |
| **Under-trust** | **Historique de performance par type** affiché dans la fiche (« précision de l'IA sur ce type : 0,94 sur 120 cas validés ») · preuves physiques (graphes, voisins) · **cas passés similaires** · feedback visible (« votre correction a été intégrée ») · **earned autonomy** : un type passe de T2 à T1 seulement si la précision validée sur les N derniers cas ≥ cible (ex. 0,98 sur 200), **après validation par la gouvernance** · analyse des overrides (un type souvent corrigé déclenche une revue du modèle) |
| **Fatigue d'alerte** (cause d'under-trust) | **Regroupement en incidents** (un creux sur 55 compteurs = 1 incident, pas 55 alertes) · digest quotidien pour T0 · limites de débit |

### 9.4 Accountability (la question posée par le document : *Who is accountable when it is wrong?*)

| Acteur | Responsable de |
|---|---|
| Système IA | Recommandation, évidences, calibration (mesurée) |
| Opérateur | Décisions T2 / T3 qu'il valide ou corrige |
| Propriétaire du système (gestionnaire réseau) | **La policy T0 / T1**, qu'il a approuvée : l'IA agit seule *dans un mandat humain* |
| Équipe ML / MLOps | Surveillance de la performance, du drift, réentraînement |

Le journal chaîné permet d'attribuer chaque décision à un triplet *(version du modèle, version de la policy, opérateur)*. **Accountability = traçabilité.**

Références de cadrage :

- **NIST AI RMF 1.0** (Govern / Map / Measure / Manage).
- **EU AI Act** : les systèmes d'IA utilisés comme composants de sécurité dans la gestion d'infrastructures critiques, dont l'électricité, y sont classés à haut risque, avec obligations de supervision humaine, de journalisation et de transparence. La Tunisie n'y est pas soumise, mais c'est un benchmark crédible.
- **Loi organique tunisienne n° 2004-63** (protection des données personnelles, INPDP).

### 9.5 Interface opérateur

P1 : maquette (optionnelle). P2 : Streamlit fonctionnel.

- **File d'incidents** triée par tier et sévérité.
- **Fiche incident** : verdict, confiance, reason codes, graphe observé vs attendu, voisins, cas similaires, action recommandée.
- **Boutons** : Approuver / Rejeter / Corriger la classe / Escalader. Raison obligatoire en cas de correction.
- **Visualiseur** du journal d'audit.
- **KPI** : alertes par jour, taux d'auto-traitement, taux d'override, précision par type, détection du tampon automatique.

---

## STEP 10 — Collective intelligence architecture (Noosphere)

Statut : **[EXIGÉ] design documenté en P1** ; prototype multi-nœuds **optionnel** (« may remain a documented design »).

### 10.1 Nœud

Un nœud est un site surveillé : départ BT / quartier, usine, microgrid. Il exécute **toute** la trust layer localement (en edge au poste, ou dans une partition du serveur du gestionnaire). Les nœuds sont **hétérogènes**, comme le liste le document.

### 10.2 Partagé vs local

| Partagé | Contenu | Pourquoi |
|---|---|---|
| **Anomaly signatures** | Type, prototype du vecteur d'évidence **normalisé** (pu, z-scores, pas de valeurs brutes), descripteur de forme temporelle, reason codes, règle ou paramètres de détection, sévérité, flag « validé par un humain » | Un nœud reconnaît un motif (nouvelle fraude, nouvelle attaque) **avant de l'avoir subi** : effet « vaccination » |
| **Calibration insights** | Statistiques de dérive et de biais **par modèle de capteur**, seuils utilisés et précision / recall / FPR obtenus par type, courbes de calibration | Démarrage à froid des nouveaux nœuds ; **détection au niveau du parc** (ex. « le modèle de compteur X dérive partout »), invisible depuis un seul nœud |
| **Relevant knowledge** | Résumés d'incidents anonymisés, playbooks, issues validées par les opérateurs | Capitalisation |
| **Threat intelligence** | Indicateurs FDI / replay | Défense coordonnée |
| Mises à jour de modèle (P2 / FUTUR) | Poids fédérés (AE, classifieur), avec agrégation sécurisée et confidentialité différentielle | Modèles plus robustes sans centraliser les données |

| Reste local | Pourquoi |
|---|---|
| **Séries temporelles brutes** | Une courbe de charge à 15 min révèle présence, routines et appareils (désagrégation NILM) : donnée personnelle (loi 2004-63) |
| Identité, adresse, facturation, contrats | Donnée personnelle et commerciale |
| **Topologie exacte, localisation des actifs** | Sécurité d'infrastructure critique |
| **Suspicions individuelles de fraude** | Présomption d'innocence, risque juridique |
| Identité des opérateurs | Vie privée des employés |

**Principes** : minimisation, limitation de la finalité, sécurité, souveraineté, réduction de la surface d'attaque. **On partage la connaissance, pas la donnée.**

### 10.3 Approches de partage comparées

| Approche | Vie privée | Coût | Explicabilité | Décision |
|---|---|---|---|---|
| Data lake centralisé | Mauvaise | Moyen | — | **Rejeté** |
| **Échange de signatures et de connaissances** | Bonne | Faible | **Élevée** (les signatures sont lisibles) | **Recommandé : design P1, prototype P2** |
| Analyses fédérées (statistiques agrégées + bruit DP) | Très bonne | Faible | Élevée | P2 (pour les calibration insights) |
| Federated learning (FedAvg, ex. framework Flower) | Bonne (+ secure aggregation / DP) | Moyen–élevé | Faible (poids opaques) ; vulnérable à l'empoisonnement | **FUTUR / P2 stretch** |

### 10.4 Protocole proposé : *Noosphere Knowledge Exchange Protocol* (NKEP) [PROPOSÉ]

**Types de messages** : `SIGNATURE_PUBLISH`, `CALIBRATION_REPORT`, `PERFORMANCE_REPORT`, `ALERT_BROADCAST` (urgence inter-nœuds, ex. campagne FDI), `MODEL_UPDATE` (FL, futur).

**Champs** : `msg_id, type, schema_version, source_node (pseudonyme), timestamp, payload, privacy_level, provenance {model_version, policy_version}, human_validated, ttl, signature (Ed25519)`.

**Cycle de vie :**

```
Détection locale → validation humaine locale → généralisation/anonymisation
→ contrôle de confidentialité (seuils d'agrégation, bruit DP sur les statistiques)
→ publication au registre → les nœuds récepteurs l'appliquent en SHADOW MODE
   (évaluée sur les données locales, sans effet sur les décisions)
→ adoption seulement si la validation locale passe ET l'opérateur local approuve
→ feedback (utile / inutile) → mise à jour de la réputation de la source
```

**Défenses** :

- Messages signés.
- Réputation des sources.
- **Quorum** : un motif devient « confirmé réseau » quand au moins k nœuds l'ont validé.
- Agrégation robuste (médiane, moyenne tronquée) pour le FL.
- **Le shadow mode protège contre l'empoisonnement** par un nœud compromis.
- Limites de débit.

L'humain reste dans la boucle **à chaque nœud** : la connaissance partagée est une *hypothèse*, jamais une vérité imposée.

**Topologie** : registre central opéré par le gestionnaire (P2) ; gossip décentralisé (FUTUR).

### 10.5 Cadrage « lightweight multi-agent »

- **Node Agent** (un par nœud) : perçoit les données locales, décide selon sa policy locale, communique via NKEP.
- **Knowledge Broker** : registre, quorum, réputation.
- *(Futur)* **Federation Coordinator** : rounds de FL.

Ce sont des agents logiciels **à base de règles** (pas de LLM). Ils satisfont l'indice *lightweight multi-agent concepts* sans surenchère.

### 10.6 Expérience mesurable (P2)

- Simuler 3–5 nœuds hétérogènes : pénétration PV différente, modèles de compteurs différents, climat côtier (Tunis) vs intérieur chaud (Tozeur).
- Introduire un **nouveau** type d'anomalie d'abord au nœud 1.
- Mesurer le délai de détection et le recall aux nœuds 2–5 **avec et sans partage** : c'est le *collective defense gain*.
- Mesurer aussi les octets partagés et l'absence de toute donnée brute transmise.

---

## STEP 11 — LLM / RAG / Agentic AI assessment

**Principe directeur [PROPOSÉ] : le LLM est une couche de présentation, jamais une couche de décision.**

| # | Cas d'usage | Décision | Justification | Alternative plus simple | Coût / risque | Phase |
|---|---|---|---|---|---|---|
| 1 | Générer l'explication à partir de zéro | **DON'T** | Risque d'hallucination, contraire à « vérifiable » | Templates déterministes (suffisants) | Hallucination | — |
| 2 | Reformuler l'explication structurée en rapport opérateur (FR / AR / EN) | **FUTURE (optionnel P2)** | Lisibilité, multilingue | Templates multilingues | Garde-fous : entrée = JSON de faits seulement ; post-contrôle que **chaque nombre du texte existe dans la source** ; repli sur le template | P2 |
| 3 | Copilote Q&A opérateur (« pourquoi M08 ? », « cas similaires ? ») | **FUTURE** | Exploration du journal d'audit | Filtres UI + recherche | Outils en lecture seule | P2 stretch |
| 4 | RAG sur normes et procédures (EN 50160, IEEE 1159, procédures de maintenance) | **DON'T en P1, FUTURE** | Utile seulement quand le corpus est grand et non structuré (vrai chez un gestionnaire réseau, pas chez nous) | **Table de correspondance type → procédure** | Pipeline d'indexation, qualité du retrieval | FUTUR |
| 5 | Retrouver les incidents passés similaires | **USE, sans LLM** | Aide réelle à la décision, réduit l'under-trust | **kNN sur les vecteurs d'évidence** (raisonnement à base de cas) | Faible | P2 |
| 6 | Agent d'investigation (LLM + outils : voisins, météo, historique) | **FUTURE** | Notre pipeline collecte déjà ces évidences **de façon systématique et déterministe** ; un agent ajouterait du non-déterminisme et de la complexité d'audit | Pipeline d'évidence déterministe | Non-déterminisme, coût, audit. Si construit : outils en lecture seule, nombre d'étapes borné, trace complète, recommandation seulement | FUTUR |
| 7 | LLM qui classe ou décide | **DON'T** | Non calibré, non auditable, latence ; contraire à « avoid black-box » | Couches 1–3 | — | — |
| 8 | LLM qui génère les scénarios d'anomalie | **DON'T** | Le générateur physique est plus rigoureux et reproductible | Générateur paramétrique | — | — |
| 9 | Bulletin hebdomadaire de la Noosphere | **FUTURE** | Synthèse lisible des signatures partagées | Rapport templatisé | — | FUTUR |
| 10 | Multi-agent **dans** un nœud | **DON'T** | Une suite de fonctions renommée « agents » n'apporte rien et serait perçue comme du *buzzword engineering* | Pipeline | — | — |
| 11 | Multi-agent **entre** nœuds | **USE (concept)** | Correspond à l'indice du document ; autonomie locale + coordination | — | Faible si les agents sont à base de règles | Design P1, prototype P2 |

**Souveraineté et sécurité** : envoyer des données réseau à une API LLM étrangère pose problème pour un gestionnaire national. Si un LLM est utilisé, préférer un **modèle open-weight local**, hors du chemin critique et asynchrone.

**Message pour le jury** : « Nous avons évalué LLM / RAG / agents et les avons placés là où ils apportent une valeur mesurable, pas au cœur de la décision. » C'est un signal de maturité.

---

## STEP 12 — Phase 1 architecture (single node)

```
 SOURCES  [Tête PQ 1 min + event records] [Compteurs 15 min] [Onduleurs PV] [Météo] [Métadonnées]
                                      │
 (1) Ingestion & alignement multi-résolution          P1: batch Parquet │ P2: rejeu en flux
                                      │
 (2) Validation (contrats de données) ──► flags de validation = ÉVIDENCES (pas de suppression)
                                      │
 (3) Preprocessing : per-unit, désaisonnalisation, masques de manquants
                                      │
 (4) Features multi-échelles : par capteur · capteur virtuel · spatiales · physiques · contexte
                                      │
 (5) DÉTECTION
     ├─ 5a Règles & physique ────────────────────► reason codes
     ├─ 5b Capteur virtuel + robust-z + CUSUM ───► scores (drift, biais)
     └─ 5c Isolation Forest (challengers OCSVM, AE) ► scores multivariés
                                      │
 (6) Constructeur d'incidents (regroupement temps × espace)
                                      │
 (7) ATTRIBUTION : GRID_EVENT / EQUIPMENT_FAULT / DATA_QUALITY + sous-type   [P1 règles │ P2 EBM]
                                      │
 (8) Calibration & confiance (+ conformal en P2) │ Explication : reason codes + SHAP/EBM + templates
                                      │
 (9) Moteur de décision (policy-as-code T0–T3)
          │                                   │
   Actions auto sur la donnée        (10) Interface opérateur : approve / reject / override
          │                                   │
 (11) Journal d'audit chaîné par hash ◄────────┘
                                      │
 (12) Boucle de feedback : labels opérateur → recalibration des seuils / réentraînement (sous gates)
                                      │
 (13) Connecteur Noosphere (NKEP) : signatures et calibration sortantes, entrées en shadow mode
```

### 12.1 Où intervient quelle technologie

| Bloc | Technologie | Justifiée ? |
|---|---|---|
| 2, 5a, 9 | Règles déterministes | Oui : garde-fous, auditabilité, policy |
| 5b | Statistique + régression (capteur virtuel) | Oui : cœur de l'attribution |
| 5c | ML non supervisé (IF ; AE challenger) | Oui : anomalies multivariées et nouvelles |
| 7 | ML interprétable supervisé sur simulation (EBM) | Oui en P2, après la baseline à règles |
| 8 | Calibration isotonique, conformal | Oui : confiance mesurable |
| 8 (texte) | Templates (LLM optionnel en P2) | Templates suffisent |
| 13 | Agents logiciels à règles | Oui (concept Goal 4) |
| Deep learning lourd, RAG, agents LLM | — | Non en P1 (cf. STEP 11) |

### 12.2 Découpage par phase

| Composant | **P1 (15/10)** | **P2 (12/12)** | **FUTUR** |
|---|---|---|---|
| Baseline données | Générateur analytique (Plan B) | Load flow pandapower (Plan A) | Données réelles (partenariat) |
| Injection d'anomalies | Types C1–C7, A1, A3, A4 + config YAML | Catalogue complet + scénarios ambigus | Anomalies issues des retours terrain |
| Détection | Règles + robust-z + IF (premières métriques) | + CUSUM, capteur virtuel complet, OCSVM, AE | Deep TS / GNN si justifié |
| Attribution | Design + règles simples | EBM vs LightGBM + SHAP | — |
| Confiance | Design | Calibration + conformal | — |
| Explication | Design + catalogue de reason codes | Templates + SHAP regroupé | LLM local pour la rédaction |
| Gouvernance | Matrice + policy (document) | Moteur policy-as-code + UI Streamlit | Workflow d'approbation de la policy |
| Audit | Schéma | JSONL / SQLite chaîné | WORM, rétention |
| Noosphere | **Design documenté (exigé)** | Simulation 3–5 nœuds + NKEP | FL, DP, inter-gestionnaires |

**Stack [PROPOSÉ]** : Python 3.11 · pandas / pyarrow · numpy / scipy · scikit-learn · shap · interpret (EBM) · PyOD (optionnel) · pandapower (P2) · pandera · Streamlit (P2) · FastAPI (P2) · MLflow (P2) · pytest. Tout est open source : pas de coût de licence.

---

## STEP 13 — Correspondance avec les livrables Phase 1

| Exigence [EXIGÉ] | Où | État visé au 15/10 |
|---|---|---|
| Proposal — Scope | project-proposal §2 | Rédigé |
| Proposal — Objectives | §3 (objectifs mesurables) | Rédigé |
| Proposal — Data / anomaly-simulation plan | §4 + catalogue | Rédigé |
| Proposal — Preliminary design × 4 goals | §5.1–5.4 | Rédigé |
| Repo / Kaggle — Dataset | `data/simulated/` (échantillon) + Kaggle Dataset (complet) + script de régénération | **À produire** |
| Repo / Kaggle — Code Phase 1 | `src/energymind/simulation`, `injection`, `detection` (baseline), notebooks 01–04 | **À produire** |
| Documentation de la génération des anomalies | `configs/anomalies.yaml` + `docs/anomaly-catalog.md` | **À produire** |

**Correspondance avec le barème :**

| Critère | Ce qui le sert |
|---|---|
| Adherence 10 | Matrice de traçabilité dans le proposal |
| Technical 20 | Approche physics-informed, stratégie d'évaluation rigoureuse (event-level, calibration, held-out) |
| Quality 10 | Schéma d'architecture, figures d'anomalies, README soigné |
| Innovation 10 | Capteur virtuel physique pour l'attribution, earned autonomy, confiance conforme, partage NKEP en shadow mode, mesure expérimentale de l'over-trust |
| Bonus business 1 | Annexe B |

### Plan des prochaines 24 h (5 personnes) — **priorités**

| Rôle | P0 (indispensable) | P1 (si le temps le permet) |
|---|---|---|
| R1 Data / simulation | Générateur baseline Plan B (1 nœud, 55 compteurs, 1 an, 15 min) + export Parquet | Profils PVGIS / Open-Meteo réels |
| R2 Injection | Injecteurs C1, C2, C4, C6, C7, A1, A3 + `anomalies.yaml` + `events.csv` | C9 (h1, h2), A4 |
| R3 Détection | Règles + robust-z + Isolation Forest + métriques event-level préliminaires (notebook 04) | SHAP sur IF (1 figure) |
| R4 Proposal | Finaliser [project-proposal.md](project-proposal.md) → PDF ; schéma d'architecture | Annexe business |
| R5 Repo / qualité | README, structure, data card, Kaggle Dataset, relecture croisée, **vérification des sources citées** | Figures d'exemples d'anomalies |

> En Phase 1, des **résultats préliminaires**, même modestes et présentés honnêtement (« baseline, à améliorer en P2 »), valent mieux que des promesses. Aucun chiffre ne doit apparaître dans le proposal s'il n'a pas été mesuré.

---

## STEP 14 — Structure GitHub / Kaggle

```
energymind-tunisia/
├── README.md                     # pitch, quickstart, résultats P1, liens Kaggle
├── LICENSE                       # MIT ou Apache-2.0
├── requirements.txt              # (pyproject.toml en P2)
├── configs/
│   ├── node_default.yaml         # topologie, capteurs, résolutions, PV, horizon
│   ├── anomalies.yaml            # CATALOGUE = documentation exécutable de la génération
│   ├── detection.yaml            # fenêtres, seuils
│   └── policy.yaml               # politique d'escalade (P2)
├── data/
│   ├── README.md                 # data card : sources, licences, schéma, génération
│   ├── external/                 # téléchargements publics (gitignored) + script
│   ├── baseline/                 # baseline propre (échantillon versionné)
│   └── simulated/                # measurements.parquet, events.csv, labels.parquet (échantillon)
├── docs/
│   ├── 00-analyse-architecture-phase1.md   # (ce document, interne)
│   ├── project-proposal.md (+ .pdf)
│   ├── anomaly-catalog.md        # généré depuis anomalies.yaml
│   ├── architecture.md, escalation-governance.md, noosphere-protocol.md,
│   │   evaluation-protocol.md, business-case.md     # P2 (extraits du proposal en P1)
│   └── figures/
├── notebooks/
│   ├── 01_data_sources_exploration.ipynb
│   ├── 02_baseline_generation.ipynb
│   ├── 03_anomaly_injection_showcase.ipynb
│   └── 04_baseline_detection_eval.ipynb
├── src/energymind/
│   ├── data/          # schéma, chargement, validation (pandera)
│   ├── simulation/    # générateur de réseau, charge, PV, contexte
│   ├── injection/     # un injecteur par type d'anomalie + registre
│   ├── features/
│   ├── detection/     # règles, physique, statistique, ml
│   ├── attribution/   # P2
│   ├── explain/       # reason codes, shap, templates (P2)
│   ├── governance/    # moteur de policy, journal d'audit (P2)
│   └── evaluation/    # métriques event-level, calibration
├── app/               # UI opérateur Streamlit (P2)
├── scripts/           # generate_dataset.py, run_baseline.py
└── tests/             # injecteurs (labels = zones injectées), contrôles physiques
```

**Écarts par rapport à la structure proposée initialement :**

- `injection/` est séparé de `simulation/` : baseline propre vs corruption, deux responsabilités distinctes et testables.
- `configs/anomalies.yaml` sert de documentation exécutable.
- `governance/` et `app/` sont ajoutés pour le Goal 3.
- `data/external` est gitignored (licences, taille).

**Kaggle** : publier un **Kaggle Dataset** pour les fichiers lourds (la limite GitHub est de 100 Mo par fichier) et un **Kaggle Notebook** qui reprend les notebooks 03 et 04. Le document accepte « and/or » ; les deux augmentent la visibilité.

---

## STEP 15 — Evaluation strategy

### 15.1 Métriques

| Métrique | Définition | Niveau |
|---|---|---|
| Précision / recall / F1 | Événement détecté si au moins une alarme chevauche l'événement (avec tolérance). **Pas de point-adjust**, qui gonfle artificiellement les scores (Kim et al., AAAI 2022). | Événement |
| FPR | Fausses alarmes par capteur-jour normal ; **alertes / jour / nœud** (vue opérateur) | Fenêtre, nœud |
| FNR | Par classe et par sévérité | Événement |
| Latence de détection | Onset → première alarme ; pour la dérive : **amplitude au moment de la détection** | Événement |
| Attribution | F1 macro sur 3 classes, matrice de confusion, **taux de mauvaise attribution critique A → C** | Incident |
| Calibration | ECE, Brier, reliability diagram ; couverture conforme (P2) | Incident |
| Qualité des explications | hit@k, stabilité, fidélité, étude humaine (8.7) | Incident |
| Latence de réponse | Temps de calcul par intervalle ; bout en bout jusqu'à l'opérateur ; temps de décision opérateur (P2) | Système |
| Gouvernance | % auto-traité, % escaladé, **taux d'erreur des actions automatiques**, taux d'override | Système |
| Robustesse | Courbes performance vs sévérité, bruit, taux de manquants ; sous-types tenus à l'écart ; transfert vers un autre nœud | — |

### 15.2 Scénarios de test

| # | Scénario | Génération | Verdict attendu | Tier attendu |
|---|---|---|---|---|
| 1 | Fonctionnement normal (incl. pic estival, Ramadan) | Baseline | Aucune alarme | — |
| 2 | Événement réseau réel | A1, A2, A3, A4 | GRID_EVENT | T2 / T3 |
| 3 | Dégradation capteur | C4, C5 | DATA_QUALITY | T0 / T1 |
| 4 | Dérive capteur | C1 (3 sévérités) | DATA_QUALITY / drift | T1 |
| 5 | Lectures biaisées | C2, C3 | DATA_QUALITY / biais | T1 |
| 6 | Lectures corrompues | C6, C7, C8 | DATA_QUALITY | T0 |
| 7 | Lectures falsifiées | C9 (h1–h6), C10 | DATA_QUALITY / falsification | T2 / T3 |
| 8 | Anomalies multiples simultanées | ex. A4 + C1 | Les deux | T2 |
| 9 | Événement ambigu | AMB-1 à AMB-5 | Hypothèses classées | T2 |
| 10 | Faible confiance | Sévérités basses, données manquantes | Flag « évidence insuffisante » | T1 / T2 |
| (+) | Défaut d'équipement | B1, B2, B3 | EQUIPMENT_FAULT | T2 |

### 15.3 Baselines de comparaison et rigueur

- Comparer à : **seuil EN 50160 seul** (ce que ferait un système naïf), **règles seules**, **IF seul**. Cela montre la valeur ajoutée de chaque couche.
- **≥ 5 seeds**, moyenne ± écart-type, intervalles de confiance par bootstrap.
- Deux jeux de test : équilibré et prévalence réaliste.

---

## STEP 16 — Risques, ambiguïtés et questions ouvertes

### 16.1 Risques

| Risque | Impact | Mitigation |
|---|---|---|
| **Échéance P1 demain** | Livrable incomplet | Priorisation P0 (STEP 13) ; résultats préliminaires assumés |
| **Circularité de la simulation** (on conçoit à la fois les anomalies et les détecteurs) | Scores surestimés, critiqués par le jury | Injection en aveugle, sous-types tenus à l'écart, test sim-to-sim, sévérités basses |
| Réalisme de la baseline (profils non tunisiens) | Crédibilité | Reprofilage climat / Ramadan, calibration sur agrégats STEG si disponibles, limites écrites |
| Sur-ingénierie (LLM, multi-agent, deep learning) | Dispersion, perte de crédibilité | STEP 11 ; parcimonie |
| La dérive contamine le réentraînement | Le modèle apprend la dérive comme normale | Exclusion des capteurs suspects ; réentraînement sous gates |
| FDI furtive multi-capteurs | Non détectée | Limite assumée + défense en profondeur (sécurité des communications) |
| Fausse accusation de fraude | Préjudice | T2 obligatoire, formulation prudente |
| Sources citées inexactes | Crédibilité | Vérifier chaque référence (STEG, PROSOL, datasets) avant soumission |
| Charge de calcul du Plan A | Retard P2 | 15 min sur 1 an ; 1 min sur des semaines ciblées |

### 16.2 Ambiguïtés du document officiel

1. **« A working single-node prototype is required »** : en Phase 1 ou en Phase 2 ? Le barème place *Prototype Functionality* en phase finale, et la P1 exige seulement « code developed during Phase 1 ». *Interprétation : prototype exigé en P2 ; en P1, du code fonctionnel partiel.*
2. **« Automatic corrective actions »** : sur la donnée ou sur le réseau ? *Interprétation : sur la donnée (réversible) ; le réseau reste sous décision humaine.* À écrire explicitement.
3. *Equipment faults* vs *natural equipment failures* : distinction non définie. *Interprétation : abrupt vs progressif.*
4. Format, longueur et langue du proposal non précisés. *Choix : anglais, ~10–12 pages, PDF + Markdown dans le repo.*
5. Phase 2 : « Demo Video » et « 5-Minute Presentation » sont formulés de façon fusionnée ; la section Pitching parle de 5 min de présentation + 3 min de démo. À clarifier plus tard.
6. Usage d'API LLM externes : non mentionné (sans incidence en P1).

→ Possibilité d'écrire à ranimdamak@ieee.org / mohamedali.krichen@ieee.org, mais la réponse n'arrivera probablement pas avant la deadline. **Documenter nos interprétations dans le proposal** (section « Assumptions »).

### 16.3 Décisions à valider par l'équipe

1. **Scope** : quartier BT à compteurs + PV (recommandé), ou autre ?
2. **3 classes** (A / B / C) avec projection binaire, ou 2 classes strictes ?
3. **Plan B analytique pour demain** (recommandé), ou tenter pandapower tout de suite ?
4. Composition de l'équipe pour le bonus : membres PES / IES / YP ?
5. GitHub seul, ou GitHub + Kaggle ?
6. Nom du protocole et branding (NKEP, « Noosphere »).

---

## ANNEXE A — Vision production-ready

| Sujet | P1 | P2 | Production future |
|---|---|---|---|
| Passage à l'échelle | Batch pandas | Un service par nœud | Edge au poste + central ; MQTT / Kafka ; partitionnement par nœud |
| Observabilité / logs | Logging Python | Logs structurés + métriques | OpenTelemetry, Prometheus / Grafana |
| Monitoring modèle | Métriques offline | Rapports de drift (ex. Evidently) | Continu ; alertes ; **sensible à la saisonnalité** (l'été n'est pas une « dérive ») |
| Versioning | git + seeds | MLflow (modèles), DVC (données) | Registre avec workflow d'approbation |
| Sécurité | — | Authentification UI, messages signés | IEC 62443, mTLS, RBAC, gestion des secrets, tests adversariaux |
| Vie privée | Données synthétiques | Minimisation | Analyse d'impact (DPIA), conformité INPDP, DP pour le partage |
| Audit | JSONL chaîné | Base en ajout seul | Stockage WORM, politique de rétention |
| Pannes / repli | — | Mode règles seules | Watchdog, modes dégradés ; *fail-safe = escalader* |
| Réentraînement | Manuel | Planifié avec gates (champion / challenger, shadow) | Entraînement continu, **promotion approuvée par un humain** |
| Déploiement | Notebooks / scripts | Docker + FastAPI + Streamlit | Kubernetes / edge, CI/CD, canary |
| Intégration | CSV / Parquet | API REST | Head-end system / MDMS (compteurs DLMS/COSEM), SCADA / IEC 61850, modèle CIM (IEC 61968/61970) |
| Latence | Offline | < 1 s / intervalle | Streaming |

## ANNEXE B — Business scope (bonus) : modèle de coût à hypothèses explicites

**Toutes les valeurs sont des hypothèses à valider. Aucun chiffre ne doit être présenté comme une donnée STEG.**

**Scénario pilote** : 1 district, **50 postes MT/BT (nœuds)** × ~100 compteurs = **~5 000 compteurs** ; compteurs et head-end AMI supposés **déjà déployés**.

**Volumétrie** :

- Compteurs : 96 relevés/jour × ~6 champs × 8 octets ≈ 4,6 Ko/compteur/jour, soit **~23 Mo/jour, ~8–9 Go/an**.
- Têtes 1 min : 50 × 1 440 × 15 champs × 8 octets ≈ **9 Mo/jour**.

Le stockage est négligeable. L'inférence (IF + règles toutes les 15 min) se mesure en millisecondes : **un serveur CPU suffit** (plus un serveur de secours).

| Poste | Formule | Hypothèse illustrative |
|---|---|---|
| Développement & intégration (CAPEX) | personnes-mois × coût chargé mensuel | ~24 pm × [coût chargé d'un ingénieur, à renseigner en TND] |
| Serveurs on-prem (CAPEX) | 2 serveurs (prod + secours) | Prix local avec droits de douane, à renseigner |
| Analyseurs PQ en tête (CAPEX, **si absents**) | 50 × prix unitaire classe A | Souvent le poste le plus cher, à vérifier |
| Passerelles edge (optionnel) | 50 × prix unitaire | Seulement si traitement au poste |
| MLOps / maintenance (OPEX) | 0,5–1 ETP | — |
| Charge opérateur additionnelle (OPEX) | escalades/jour × temps de traitement | ex. 14 escalades/jour × 5 min ≈ 1,2 h/jour ≈ 0,15–0,2 ETP |
| Réentraînement continu | heures CPU/mois | Négligeable ; labels issus du workflow opérateur (pas d'étiquetage dédié) |
| Licences | — | 0 (open source) |

**Leviers de valeur** (formules, pas de chiffres inventés) :

- **Pertes non techniques** récupérées : ΔkWh × tarif.
- **Interventions évitées** : déplacements inutiles quand c'est « juste le capteur ».
- **Actions automatiques erronées évitées.**
- **Sécurité** : détection précoce des mauvais contacts.
- **Qualité de données** pour la facturation et la prévision.

ROI = (Σ valeurs annuelles − OPEX) / CAPEX.

**Déploiement** : pilote 6 mois (1 district, mode shadow) → montée en charge régionale → national.

---

## Références (à vérifier avant citation)

- Liu, Ting & Zhou (2008). *Isolation Forest*. IEEE ICDM.
- Schölkopf et al. (2001). *Estimating the support of a high-dimensional distribution*. Neural Computation. (One-Class SVM)
- Page (1954). *Continuous inspection schemes*. Biometrika. (CUSUM)
- Lundberg & Lee (2017). *A unified approach to interpreting model predictions*. NeurIPS. (SHAP) ; Lundberg et al. (2020), Nature Machine Intelligence. (TreeSHAP)
- Ribeiro, Singh & Guestrin (2016). *"Why should I trust you?"*. KDD. (LIME)
- Alvarez-Melis & Jaakkola (2018). *On the robustness of interpretability methods*. ICML WHI.
- Nori et al. (2019). *InterpretML: A unified framework for machine learning interpretability*. arXiv. (EBM)
- Guo et al. (2017). *On calibration of modern neural networks*. ICML. (ECE)
- Angelopoulos & Bates (2023). *Conformal prediction: A gentle introduction*. Foundations and Trends in ML.
- Kim et al. (2022). *Towards a rigorous evaluation of time-series anomaly detection*. AAAI.
- Jokar, Arianpoo & Leung (2016). *Electricity theft detection in AMI using customers' consumption patterns*. IEEE Trans. Smart Grid.
- Liu, Ning & Reiter (2009). *False data injection attacks against state estimation in electric power grids*. ACM CCS.
- McMahan et al. (2017). *Communication-efficient learning of deep networks from decentralized data*. AISTATS. (FedAvg)
- Thurner et al. (2018). *pandapower*. IEEE Trans. Power Systems.
- EN 50160 — Voltage characteristics of electricity supplied by public distribution networks.
- IEEE Std 1159-2019 — Recommended Practice for Monitoring Electric Power Quality.
- IEEE PES — European Low Voltage Test Feeder.
- NIST AI Risk Management Framework 1.0 (2023) ; Règlement (UE) 2024/1689 (AI Act).
- Loi organique tunisienne n° 2004-63 du 27 juillet 2004 (protection des données personnelles).
