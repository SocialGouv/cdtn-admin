# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

# [2.83.0](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/compare/v2.82.1...v2.83.0) (2026-12-02)


### Bug Fixes

* **build:** tout le réseau des builds par le proxy et relances sur panne de runner ([c27780b](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/commits/c27780bd87cfd64407fe36902c02e5ff2d1e4fb7))
* **ci:** réparation du hook precommit, ajout de pytest en CI et correction d'un lien du README ([#1751](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/issues/1751)) ([cdd5676](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/commits/cdd5676ee630c700eb989fd0f15f3480430d1556))
* script d'anonymisation rejouable sur une base déjà anonymisée ([8454924](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/commits/84549242ae4d9f68eb143fca82db112b8b9fc193))


### Features

* **analysis:** taux de réponse et score de l'évaluation des contributions ([#7587](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/issues/7587)) ([#1744](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/issues/1744)) ([5ca5e3e](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/commits/5ca5e3eb89c9aa1627fd4f1fd10517a961606bca))
* **build:** cache de toutes les étapes des builds ([508aa99](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/commits/508aa994aecb53e047283aa718eef6f2be74ce54))
* **settings:** NPS widget on/off switch in the admin ([0daae42](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/commits/0daae42daf447567cbb55a7d5ed1aa53fd2beeba))



## [2.80.2](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/compare/v2.80.1...v2.80.2) (2026-11-26)





## [2.82.1](https://pic.sg.social.gouv.fr/socialgouv/produits-dnum/citoyens/cdtn/cdtn-admin/compare/v2.82.0...v2.82.1) (2026-11-26)

**Note:** Version bump only for package cdtn-admin





## [2.80.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.80.1...v2.80.2) (2026-11-26)

### Bug Fixes

- **export:** information - include introduction to searchable text ([#1747](https://github.com/SocialGouv/cdtn-admin/issues/1747)) ([6d5e6d1](https://github.com/SocialGouv/cdtn-admin/commit/6d5e6d1fa9a31c82f3820234e80831aadb052106))

### Features

- **analysis:** ajout de la retention brut-net ([#1729](https://github.com/SocialGouv/cdtn-admin/issues/1729)) ([5528223](https://github.com/SocialGouv/cdtn-admin/commit/55282236ecf408a24239660e9bd2ae54f4ebf07b))

## [2.80.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.80.0...v2.80.1) (2026-11-13)

### Bug Fixes

- **export:** indexe le contenu des actualités en texte brut pour la recherche ([#1740](https://github.com/SocialGouv/cdtn-admin/issues/1740)) ([48f7319](https://github.com/SocialGouv/cdtn-admin/commit/48f731946b41f5c394415037d3170e36ec797019))

### Features

- **analysis:** serveurs MCP Matomo et Metabase pour Claude Code ([#1741](https://github.com/SocialGouv/cdtn-admin/issues/1741)) ([21cd89d](https://github.com/SocialGouv/cdtn-admin/commit/21cd89d2faad548b4eca73597bd08ce35b3a0eb0))

# [2.80.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.79.2...v2.80.0) (2026-11-12)

### Bug Fixes

- empêcher la double création, sauvegarde et publication des contenus ([#1736](https://github.com/SocialGouv/cdtn-admin/issues/1736)) ([da40968](https://github.com/SocialGouv/cdtn-admin/commit/da40968773f4b0b8bbc6c8b21bee135cf177d0fa))
- **news:** suppression d'image visible et notification à gauche ([#1742](https://github.com/SocialGouv/cdtn-admin/issues/1742)) ([ea9b598](https://github.com/SocialGouv/cdtn-admin/commit/ea9b5985d97eab58ddb68def7f306b29ad4f9c02))

### Features

- **analysis:** parcours après contribution et fiche SP ([#7562](https://github.com/SocialGouv/cdtn-admin/issues/7562)) ([#1738](https://github.com/SocialGouv/cdtn-admin/issues/1738)) ([75a4432](https://github.com/SocialGouv/cdtn-admin/commit/75a44328fce1619610ab4f0287bdd873c94c4e99))
- **frontend:** image Docker unique pour tous les environnements ([#1743](https://github.com/SocialGouv/cdtn-admin/issues/1743)) ([4947f1c](https://github.com/SocialGouv/cdtn-admin/commit/4947f1c4afc52e2b48f6f72a23cf1e8a6e9d0ca3))
- skill metabase pour créer des dashboard ([e378e2c](https://github.com/SocialGouv/cdtn-admin/commit/e378e2c3ab9bf98b27f961f5a02a15384c806e1a))

## [2.79.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.79.1...v2.79.2) (2026-11-02)

### Bug Fixes

- **contribution:** ne contrôler le surlignage que pour le type « Afficher la réponse » ([#1737](https://github.com/SocialGouv/cdtn-admin/issues/1737)) ([573b592](https://github.com/SocialGouv/cdtn-admin/commit/573b59263c88593a46448b838541a8a86ed330a8))

## [2.79.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.79.0...v2.79.1) (2026-10-30)

### Bug Fixes

- **news:** image facultative ([#1735](https://github.com/SocialGouv/cdtn-admin/issues/1735)) ([a978600](https://github.com/SocialGouv/cdtn-admin/commit/a97860087baae8c6096f1a2b4d6c1b798958f255))

# [2.79.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.78.1...v2.79.0) (2026-10-29)

### Features

- **contribution:** amélioration de la création d'une contribution ([#1727](https://github.com/SocialGouv/cdtn-admin/issues/1727)) ([d45b740](https://github.com/SocialGouv/cdtn-admin/commit/d45b74004875dc3b2980f3aa04ca60eb0b829d7b))

## [2.78.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.78.0...v2.78.1) (2026-10-23)

### Bug Fixes

- **news:** date de première publication conservée, modification à chaque publication ([#1731](https://github.com/SocialGouv/cdtn-admin/issues/1731)) ([ae6e86c](https://github.com/SocialGouv/cdtn-admin/commit/ae6e86c400cb5a9494f1868fc39a6e0f69612272))
- **security:** bump Node.js to 24.22.1 (October 2026 security releases) ([#1732](https://github.com/SocialGouv/cdtn-admin/issues/1732)) ([106d325](https://github.com/SocialGouv/cdtn-admin/commit/106d32501966d233bb331c1237f20616036bfaad))

# [2.78.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.16...v2.78.0) (2026-10-23)

### Features

- **contributions:** date de mise à jour automatique à la publication ([#1726](https://github.com/SocialGouv/cdtn-admin/issues/1726)) ([3b0ed2f](https://github.com/SocialGouv/cdtn-admin/commit/3b0ed2ff7ae22bd7df968f56d40e1d87e27b3355))
- **export:** liens recommandés des fiches service-public (pipeline L2) ([#1719](https://github.com/SocialGouv/cdtn-admin/issues/1719)) ([c077d63](https://github.com/SocialGouv/cdtn-admin/commit/c077d6318a2596312e7ad3544f9c5e297997cba5))
- **news:** image, « Pour aller plus loin » et « Références » avec texte d'introduction ([#1722](https://github.com/SocialGouv/cdtn-admin/issues/1722)) ([180509d](https://github.com/SocialGouv/cdtn-admin/commit/180509d2276c807e48451ca404c750b57e75c69e))
- **news:** lastmod à minuit Paris, dates tolérantes et heure de publication des actualités ([#1730](https://github.com/SocialGouv/cdtn-admin/issues/1730)) ([47b86f4](https://github.com/SocialGouv/cdtn-admin/commit/47b86f487b82437407780a84f4c7832028478708))

## [2.77.16](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.15...v2.77.16) (2026-10-20)

### Features

- **analysis:** ajout des données sur les actualités ([#1728](https://github.com/SocialGouv/cdtn-admin/issues/1728)) ([dfa7c18](https://github.com/SocialGouv/cdtn-admin/commit/dfa7c1826ee58745e280f172e6644f35fb3e01b2))

## [2.77.15](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.14...v2.77.15) (2026-10-20)

### Features

- **analysis:** clean des scripts d'aggrégation ([7eebf52](https://github.com/SocialGouv/cdtn-admin/commit/7eebf52bd3bf9460a3912df2ea539ffd9e734953))
- **analysis:** taux de completion des pages modèles ([#1724](https://github.com/SocialGouv/cdtn-admin/issues/1724)) ([d10aeb5](https://github.com/SocialGouv/cdtn-admin/commit/d10aeb512a5f66c14ee296f7e65882d04f38e3ca))

## [2.77.14](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.13...v2.77.14) (2026-10-13)

### Features

- **analysis:** migration du calcul du taux de completion sur les contributions ([#1720](https://github.com/SocialGouv/cdtn-admin/issues/1720)) ([4a0d889](https://github.com/SocialGouv/cdtn-admin/commit/4a0d889998d179e4794ad59b0fc007c2455cbbed))
- **analysis:** taux de personnalisation des simulateurs ([#1716](https://github.com/SocialGouv/cdtn-admin/issues/1716)) ([35afc11](https://github.com/SocialGouv/cdtn-admin/commit/35afc11b2984855c46744854ed7ea1fc103833f5))

### Performance Improvements

- **ci:** préserve le cache d'install pnpm au travers des releases ([#1715](https://github.com/SocialGouv/cdtn-admin/issues/1715)) ([aa633bc](https://github.com/SocialGouv/cdtn-admin/commit/aa633bcb0ad6a250009a94ed69b760bb245658bd))

## [2.77.13](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.12...v2.77.13) (2026-09-22)

### Features

- **outils:** simulateur d'indemnité de départ à la retraite ([#1714](https://github.com/SocialGouv/cdtn-admin/issues/1714)) ([a27e9cc](https://github.com/SocialGouv/cdtn-admin/commit/a27e9cc137c5511030a63a2020f88b9a26a9cc18))
- **themes:** ajout d'un description sur les thèmes ([#1712](https://github.com/SocialGouv/cdtn-admin/issues/1712)) ([5c2349c](https://github.com/SocialGouv/cdtn-admin/commit/5c2349cfc5a9c236201e0b1fa2a3d006a7e34d29))

## [2.77.12](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.11...v2.77.12) (2026-09-18)

### Features

- **analysis:** ajout de divers analyses ([5f724e4](https://github.com/SocialGouv/cdtn-admin/commit/5f724e4d238298f56abd59777d819693d0ceee17))
- **analysis:** funnel sur les contributions ([#1711](https://github.com/SocialGouv/cdtn-admin/issues/1711)) ([23f9572](https://github.com/SocialGouv/cdtn-admin/commit/23f9572fd61c467cb0e096ada1198b128895c2b5))
- **env:** ajout dune l'IP pour l'accès à l'admin ([e2a72c1](https://github.com/SocialGouv/cdtn-admin/commit/e2a72c1012d0731990eb1c491bacb4a498822adf))

## [2.77.11](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.10...v2.77.11) (2026-07-31)

### Bug Fixes

- **upload:** correction du remplacement de fichier sur les modèles et les infographies ([#1708](https://github.com/SocialGouv/cdtn-admin/issues/1708)) ([356eec7](https://github.com/SocialGouv/cdtn-admin/commit/356eec792d46e9869bbe07feceda5e1c5bfa0631))

### Features

- **analysis:** ajout du funnel sur l'outils Trouver sa CC ([#1707](https://github.com/SocialGouv/cdtn-admin/issues/1707)) ([dda8896](https://github.com/SocialGouv/cdtn-admin/commit/dda8896703c0a80904db37f3ec7ab6726acf8e73))

## [2.77.10](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.9...v2.77.10) (2026-07-27)

### Bug Fixes

- **analysis:** erreur lors de l'ingestion des contributions ([#1706](https://github.com/SocialGouv/cdtn-admin/issues/1706)) ([c20ca15](https://github.com/SocialGouv/cdtn-admin/commit/c20ca15ea4f948eae15b2fecf6d4defe13a7b77e))

### Features

- **analysis:** ajout du job dans le docker compose + doc ([#1704](https://github.com/SocialGouv/cdtn-admin/issues/1704)) ([7aa1a97](https://github.com/SocialGouv/cdtn-admin/commit/7aa1a97047e3e8d9641232a4b0264f0acbd5edc9))

## [2.77.9](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.8...v2.77.9) (2026-07-22)

### Features

- **analysis:** ajout d'une table pour avoir le NPS ([#1705](https://github.com/SocialGouv/cdtn-admin/issues/1705)) ([206bca3](https://github.com/SocialGouv/cdtn-admin/commit/206bca3600c6dc2dee236a464cd935140f4afcb4))

## [2.77.8](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.7...v2.77.8) (2026-07-22)

### Bug Fixes

- **sitemap:** correction des URLs sur la contribution congès pour évènement familiaux ([3b28a51](https://github.com/SocialGouv/cdtn-admin/commit/3b28a51e2bb8ac1ff8c8b6876c9b30c37c6a71d9))

## [2.77.7](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.6...v2.77.7) (2026-07-15)

**Note:** Version bump only for package cdtn-admin

## [2.77.6](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.5...v2.77.6) (2026-07-10)

### Bug Fixes

- **accord:** ajout de l'ingestion des accords d'entreprise ([#1702](https://github.com/SocialGouv/cdtn-admin/issues/1702)) ([19b1ebd](https://github.com/SocialGouv/cdtn-admin/commit/19b1ebd6ca8ef3ac594414f68400a6db19fc0250))

## [2.77.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.4...v2.77.5) (2026-07-09)

### Bug Fixes

- **ci:** mise à jour de la version de node ([2a1a180](https://github.com/SocialGouv/cdtn-admin/commit/2a1a180bf151bc688567a31c527e606676d8d2fc))
- **sitemap:** ajout du slug de la convention collective dans l'URL ([#1701](https://github.com/SocialGouv/cdtn-admin/issues/1701)) ([69e125e](https://github.com/SocialGouv/cdtn-admin/commit/69e125e3f837502d2e4b5bcf0bf5f8349e56cf11))

## [2.77.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.3...v2.77.4) (2026-07-07)

### Bug Fixes

- **sitemap:** filtrer que sur les documents de type contribution ([6deb18c](https://github.com/SocialGouv/cdtn-admin/commit/6deb18c5a66ffd05a25d6fe85d99638bebdd99a4))

## [2.77.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.2...v2.77.3) (2026-07-07)

### Bug Fixes

- **sitemap:** prise en compte de la nouvelle URL pour la contrib congés pour évènements familiaux ([#1699](https://github.com/SocialGouv/cdtn-admin/issues/1699)) ([3b5ce32](https://github.com/SocialGouv/cdtn-admin/commit/3b5ce320378cbb9f4c844973e650a2f48e8ccd36))

### Features

- **analyse:** ajout du suivi des contributions par vues mensuelles ([#1697](https://github.com/SocialGouv/cdtn-admin/issues/1697)) ([0b6e529](https://github.com/SocialGouv/cdtn-admin/commit/0b6e52971e1096f77ab9f3ee3a067da956d4fe8e))
- **analysis:** mise à jour de l'analyse sur les contributions suite au changement SEO ([#1698](https://github.com/SocialGouv/cdtn-admin/issues/1698)) ([277ad0c](https://github.com/SocialGouv/cdtn-admin/commit/277ad0cd299d0e45c09b1d2d7867ba34c3baa6d1))

## [2.77.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.1...v2.77.2) (2026-07-03)

### Bug Fixes

- **dares:** exclut les accords et statuts des alertes de suppression ([#1696](https://github.com/SocialGouv/cdtn-admin/issues/1696)) ([95c388b](https://github.com/SocialGouv/cdtn-admin/commit/95c388b64ee83162db941ad02ee3043f3b34d939))

## [2.77.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.77.0...v2.77.1) (2026-07-02)

### Bug Fixes

- **dares:** correction du parsing du document des idccs ([#1694](https://github.com/SocialGouv/cdtn-admin/issues/1694)) ([c892cf1](https://github.com/SocialGouv/cdtn-admin/commit/c892cf15b6c67d7f1013483ef46d78f64dbc8831))
- **data:** mise en place du package Python pour l'analyse des statistiques ([#1690](https://github.com/SocialGouv/cdtn-admin/issues/1690)) ([42671e6](https://github.com/SocialGouv/cdtn-admin/commit/42671e62e793d82449f5e9cc21d3bc039af0d866))

# [2.77.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.76.0...v2.77.0) (2026-06-22)

### Features

- **contribution:** ajout du type bon à savoir ([#1691](https://github.com/SocialGouv/cdtn-admin/issues/1691)) ([2528235](https://github.com/SocialGouv/cdtn-admin/commit/25282351d9ac791988d36f803f62ab66a1bc9aa5))

# [2.76.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.75.1...v2.76.0) (2026-06-17)

### Features

- **contribution:** détection automatique des salaires en % du SMIC dans le challenger ([#1689](https://github.com/SocialGouv/cdtn-admin/issues/1689)) ([a91b9b8](https://github.com/SocialGouv/cdtn-admin/commit/a91b9b8ef1c07ec28748ea61ef5eaaa66cbb2b2b))
- **scripts:** dump de la BDD à une date précise (PITR) ([#1687](https://github.com/SocialGouv/cdtn-admin/issues/1687)) ([dab4fff](https://github.com/SocialGouv/cdtn-admin/commit/dab4fff43c7f197298543a9ae694593b47bff3e9))

## [2.75.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.75.0...v2.75.1) (2026-06-10)

### Features

- **outils:** renommage de l'outil Trouver sa CC ([#1669](https://github.com/SocialGouv/cdtn-admin/issues/1669)) ([18b2931](https://github.com/SocialGouv/cdtn-admin/commit/18b29314fa1e9bee105dac4e5beaf319ae4a75a9))

# [2.75.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.74.0...v2.75.0) (2026-05-28)

### Features

- **contribution:** ajout de méthodes de calcul sur le SMIC annuel ([#1685](https://github.com/SocialGouv/cdtn-admin/issues/1685)) ([2238334](https://github.com/SocialGouv/cdtn-admin/commit/223833465fb584aea750d446e3fb21b165cb2d3e))

# [2.74.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.73.4...v2.74.0) (2026-05-22)

### Features

- **contribution:** ajout d'un challenger pour les modifications du SMIC sur les contributions ([#1679](https://github.com/SocialGouv/cdtn-admin/issues/1679)) ([4681353](https://github.com/SocialGouv/cdtn-admin/commit/468135307a52b02620880ce705a23a969a34c244))

## [2.73.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.73.3...v2.73.4) (2026-05-20)

### Bug Fixes

- **contribution:** correction lors de la dépublication d'une contribution ([#1678](https://github.com/SocialGouv/cdtn-admin/issues/1678)) ([79144e4](https://github.com/SocialGouv/cdtn-admin/commit/79144e4fd613bc70e3e293c89d91abfdeec63a49))

## [2.73.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.73.2...v2.73.3) (2026-05-04)

### Bug Fixes

- updates suggestions ([#1672](https://github.com/SocialGouv/cdtn-admin/issues/1672)) ([cb811aa](https://github.com/SocialGouv/cdtn-admin/commit/cb811aa5564780c0c6742a46dab36db026f935a1))

## [2.73.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.73.1...v2.73.2) (2026-04-29)

### Bug Fixes

- **alert:** gestion du cas où une section peut avoir un titre vide ([#1670](https://github.com/SocialGouv/cdtn-admin/issues/1670)) ([1b9b52a](https://github.com/SocialGouv/cdtn-admin/commit/1b9b52a6ca9671fc6f9efcef32809274e8df56fe))

## [2.73.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.73.0...v2.73.1) (2026-04-29)

### Features

- migration vers une instance interne d'ES pour la preprod ([c08e225](https://github.com/SocialGouv/cdtn-admin/commit/c08e225a67c7f423428e1b131ffa2a831b2c3534))

# [2.73.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.72.3...v2.73.0) (2026-04-29)

### Bug Fixes

- **ingest:** update mapping, convert html to text for : contributions / infographies / informations / modèles de courrier ([#1665](https://github.com/SocialGouv/cdtn-admin/issues/1665)) ([3306881](https://github.com/SocialGouv/cdtn-admin/commit/3306881128dc2483d59522de59843c1f24ca47a1))

### Features

- migration vers une instance interne d'ES ([#1668](https://github.com/SocialGouv/cdtn-admin/issues/1668)) ([bd72d0c](https://github.com/SocialGouv/cdtn-admin/commit/bd72d0c7bc876ab02a79955200620342fa65a1a1))

## [2.72.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.72.2...v2.72.3) (2026-04-24)

### Bug Fixes

- **contribution:** mise à jour des documents quand on modifie une question ([#1667](https://github.com/SocialGouv/cdtn-admin/issues/1667)) ([e1511d6](https://github.com/SocialGouv/cdtn-admin/commit/e1511d68a71e51d5ca7d7386b9e691c07a3688bc))

## [2.72.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.72.1...v2.72.2) (2026-04-10)

### Bug Fixes

- update synonyms ([b914109](https://github.com/SocialGouv/cdtn-admin/commit/b914109a2db715b02d1f9116a3c361a6769e96f3))

## [2.72.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.72.0...v2.72.1) (2026-04-08)

### Bug Fixes

- next-env file ([e7a6b84](https://github.com/SocialGouv/cdtn-admin/commit/e7a6b84dd1ad6da714c8b6d8a18171dcca1f0f92))

# [2.72.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.71.0...v2.72.0) (2026-04-07)

### Bug Fixes

- update suggestions - boost themes & add synonym ([1b672ac](https://github.com/SocialGouv/cdtn-admin/commit/1b672acdeb52214c0b2c2663d53aaa561fcfbc4c))

### Features

- **actualites:** ajout des actualités (liste/ajout/modification) ([#1655](https://github.com/SocialGouv/cdtn-admin/issues/1655)) ([c32f837](https://github.com/SocialGouv/cdtn-admin/commit/c32f8379967cb46b8843df7194763e561bf7e487))
- **infographies:** suppression des pages informations pour l'outil comprendre sa procédure de licenciement ([#1657](https://github.com/SocialGouv/cdtn-admin/issues/1657)) ([916a0df](https://github.com/SocialGouv/cdtn-admin/commit/916a0df28b00517198c9b263385f6bf22ea8d076))

# [2.71.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.70.1...v2.71.0) (2026-03-30)

### Features

- **actualites:** ajout des types dans l'admin ([#1654](https://github.com/SocialGouv/cdtn-admin/issues/1654)) ([4e6b2b7](https://github.com/SocialGouv/cdtn-admin/commit/4e6b2b7326f82ef6214f3f5aca812b9eca464204))

## [2.70.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.70.0...v2.70.1) (2026-03-26)

### Bug Fixes

- ajout du user agent pour télécharger le fichier des conventions collectives ([#1651](https://github.com/SocialGouv/cdtn-admin/issues/1651)) ([836ba07](https://github.com/SocialGouv/cdtn-admin/commit/836ba07e314d9ab9ca6b96c7a633c7eb24e12e21))

# [2.70.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.69.0...v2.70.0) (2026-03-24)

### Features

- mise à jour de la méthode pour récupérer le contenu du ministère ([e89c189](https://github.com/SocialGouv/cdtn-admin/commit/e89c189c482bcbcf072d041e3d0c5b970745eb81))
- **tiptap:** ajout de tests unitaires sur tiptap ([#1649](https://github.com/SocialGouv/cdtn-admin/issues/1649)) ([2a4c66e](https://github.com/SocialGouv/cdtn-admin/commit/2a4c66e08ba08f7475c777c39b11d07af9aad591))

# [2.69.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.68.1...v2.69.0) (2026-03-11)

### Features

- **alert:** ne pas empêcher les alertes de tourner si le site travail-emploi n'est pas disponible ([#1646](https://github.com/SocialGouv/cdtn-admin/issues/1646)) ([d1b6aad](https://github.com/SocialGouv/cdtn-admin/commit/d1b6aad14513834d2022b7259f1358cca2bbfb52))
- **deps:** mise à jour de nextjs en 16 ; react en 19 ; react-dsfr en 1.32 ([#1645](https://github.com/SocialGouv/cdtn-admin/issues/1645)) ([08c827e](https://github.com/SocialGouv/cdtn-admin/commit/08c827e71b003818f441a71db8de31f391471f75))
- migration de yarn à pnpm ([#1644](https://github.com/SocialGouv/cdtn-admin/issues/1644)) ([8ec322e](https://github.com/SocialGouv/cdtn-admin/commit/8ec322e1bbe2cf64e4bc30b947e89f9359e78ffb))

## [2.68.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.68.0...v2.68.1) (2026-02-20)

### Bug Fixes

- **export:** update suggestions [#7107](https://github.com/SocialGouv/cdtn-admin/issues/7107) ([#1641](https://github.com/SocialGouv/cdtn-admin/issues/1641)) ([3628be1](https://github.com/SocialGouv/cdtn-admin/commit/3628be1b9faaa00ec2fa49c1a450773c671cab8e))

# [2.68.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.67.3...v2.68.0) (2026-02-10)

### Features

- **alert:** ajout du suivi des NOTA dans les kali articles ([#1642](https://github.com/SocialGouv/cdtn-admin/issues/1642)) ([7d4f802](https://github.com/SocialGouv/cdtn-admin/commit/7d4f802664ba246734807bdc153e828434ccb469))

## [2.67.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.67.2...v2.67.3) (2026-02-10)

### Bug Fixes

- **contribution:** mauvais type sur le publish d'une contribution ([1d39696](https://github.com/SocialGouv/cdtn-admin/commit/1d396960d95b957b966261f42f551015b13c5276))

## [2.67.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.67.1...v2.67.2) (2026-02-10)

### Bug Fixes

- **infographic:** impossible de mettre à jour le fichier SVG ou PDF ([#1639](https://github.com/SocialGouv/cdtn-admin/issues/1639)) ([a7ac635](https://github.com/SocialGouv/cdtn-admin/commit/a7ac635f6323170869a2b08dffdbd319f5e14efe))

## [2.67.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.67.0...v2.67.1) (2026-02-09)

### Bug Fixes

- **agreement:** erreur lors de la publication d'une convention collective ([#1638](https://github.com/SocialGouv/cdtn-admin/issues/1638)) ([8b9be00](https://github.com/SocialGouv/cdtn-admin/commit/8b9be001f54de7f19f39e659972eb816ff8281bd))
- **docs:** mise en place du test des widgets dans le projet `code-du-travail-numerique` uniquement ([#1636](https://github.com/SocialGouv/cdtn-admin/issues/1636)) ([0a5ea3b](https://github.com/SocialGouv/cdtn-admin/commit/0a5ea3b6e8d57bc5624d7c76c3b980e40073cf7c))

# [2.67.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.66.6...v2.67.0) (2026-02-05)

### Features

- **themes:** ajout de nouvelles icones ([#1635](https://github.com/SocialGouv/cdtn-admin/issues/1635)) ([ad04a76](https://github.com/SocialGouv/cdtn-admin/commit/ad04a76a881cc9c175bcbe21875c06867ee97fe3))

## [2.66.6](https://github.com/SocialGouv/cdtn-admin/compare/v2.66.5...v2.66.6) (2026-01-28)

### Bug Fixes

- **mattermost:** update deployment notification messages for clarity ([92970c6](https://github.com/SocialGouv/cdtn-admin/commit/92970c64ca7d0e938dd8ee045b4a861f37a05c89))

## [2.66.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.66.4...v2.66.5) (2026-01-28)

### Bug Fixes

- **mattermost:** release ([d6e4587](https://github.com/SocialGouv/cdtn-admin/commit/d6e458730db027d336dee7c467e2859bfc6d4165))

## [2.66.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.66.3...v2.66.4) (2026-01-28)

### Bug Fixes

- **mattermost:** set new webhook url ([70e29d0](https://github.com/SocialGouv/cdtn-admin/commit/70e29d0104882ff70cafdfeb514d26a5f59f0fe9))
- **mattermost:** use the correct channel for dev suivi mise en prod: ([2531557](https://github.com/SocialGouv/cdtn-admin/commit/2531557f4e8bccb6a5dc0ff6eb1018a9ed4010a6))

## [2.66.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.66.2...v2.66.3) (2026-01-27)

### Bug Fixes

- **mattermost:** message which failed with release info ([e4ea806](https://github.com/SocialGouv/cdtn-admin/commit/e4ea806b901c87af381f1bc8e5d389912ccf1801))

## [2.66.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.66.1...v2.66.2) (2026-01-27)

### Bug Fixes

- **release:** changelog to upload to mattermost ([9279a67](https://github.com/SocialGouv/cdtn-admin/commit/9279a672bd7a2dbe1f0599a5565560cdb7490d26))

## [2.66.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.66.0...v2.66.1) (2026-01-27)

### Features

- **mattermost:** ajout d'un message après une nouvelle release ([#1633](https://github.com/SocialGouv/cdtn-admin/issues/1633)) ([c3c599e](https://github.com/SocialGouv/cdtn-admin/commit/c3c599e3fbacaafdb08797881462e2ffc0a8a149))

# [2.66.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.65.3...v2.66.0) (2026-01-27)

### Features

- add Mattermost notification during the production deployment ([#1630](https://github.com/SocialGouv/cdtn-admin/issues/1630)) ([2815193](https://github.com/SocialGouv/cdtn-admin/commit/28151934e2fc7e46d08340d7ddde8408f6d71157))
- **themes:** modification de le génération des thèmes pour le nouveau design ([#1628](https://github.com/SocialGouv/cdtn-admin/issues/1628)) ([1aa2e8d](https://github.com/SocialGouv/cdtn-admin/commit/1aa2e8d3b8c2d932028e2722a4fd70f200346137))

## [2.65.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.65.2...v2.65.3) (2026-01-22)

### Bug Fixes

- **migrations:** use `triplet` instead of `couple` ([#1631](https://github.com/SocialGouv/cdtn-admin/issues/1631)) ([7dcc675](https://github.com/SocialGouv/cdtn-admin/commit/7dcc675161a8e027a9f95ec019e7761c8718fccb))

## [2.65.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.65.1...v2.65.2) (2026-01-22)

### Bug Fixes

- **duplica:** suppression des documents qui sont affichés plusieurs fois dans le même thème ([#1623](https://github.com/SocialGouv/cdtn-admin/issues/1623)) ([b11ab39](https://github.com/SocialGouv/cdtn-admin/commit/b11ab393c50664151655deaec6d5ba07e7fb357d))

## [2.65.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.65.0...v2.65.1) (2026-01-16)

### Bug Fixes

- **quoi-de-neuf:** correction de l'affichage de la première si celle-ci commence le 1er du mois ([#1626](https://github.com/SocialGouv/cdtn-admin/issues/1626)) ([0d25b9f](https://github.com/SocialGouv/cdtn-admin/commit/0d25b9fc413db9ccebb616dcdd1d09362315c3d3))

# [2.65.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.64.0...v2.65.0) (2026-01-14)

### Bug Fixes

- **ci:** modification des backups pour la preprod et la dev ([#1625](https://github.com/SocialGouv/cdtn-admin/issues/1625)) ([e7ab28a](https://github.com/SocialGouv/cdtn-admin/commit/e7ab28af7b4dabb9f9427a7473d0192d89a26a24))

### Features

- **quoi-de-neuf:** ajout de la page permettant d'ajouter les éléments par les admins ([#1620](https://github.com/SocialGouv/cdtn-admin/issues/1620)) ([a2de1b6](https://github.com/SocialGouv/cdtn-admin/commit/a2de1b6b9e26c00a9516d868153bd3a51584bc01))

# [2.64.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.63.0...v2.64.0) (2026-01-12)

### Features

- Mise à jour du sitemap ([#1619](https://github.com/SocialGouv/cdtn-admin/issues/1619)) ([d0253e8](https://github.com/SocialGouv/cdtn-admin/commit/d0253e814cf33983ee47ae6458c640a88d2b2922))
- **outils:** ajout de l'outil externe Mes démarches travail ([#1622](https://github.com/SocialGouv/cdtn-admin/issues/1622)) ([a70c1ba](https://github.com/SocialGouv/cdtn-admin/commit/a70c1ba4a9cf048552ee9e7e192962eb0276e7b7))

# [2.63.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.62.8...v2.63.0) (2025-12-16)

### Features

- **infographie:** intégration des infographies dans les contributions ([#1616](https://github.com/SocialGouv/cdtn-admin/issues/1616)) ([5f726ec](https://github.com/SocialGouv/cdtn-admin/commit/5f726ec84e7bbfab39afb53f190dfb205c415fe5))

## [2.62.8](https://github.com/SocialGouv/cdtn-admin/compare/v2.62.7...v2.62.8) (2025-12-10)

**Note:** Version bump only for package cdtn-admin

## [2.62.7](https://github.com/SocialGouv/cdtn-admin/compare/v2.62.6...v2.62.7) (2025-12-10)

**Note:** Version bump only for package cdtn-admin

## [2.62.6](https://github.com/SocialGouv/cdtn-admin/compare/v2.62.5...v2.62.6) (2025-12-10)

**Note:** Version bump only for package cdtn-admin

## [2.62.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.62.4...v2.62.5) (2025-12-10)

**Note:** Version bump only for package cdtn-admin

## [2.62.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.62.3...v2.62.4) (2025-12-10)

**Note:** Version bump only for package cdtn-admin

## [2.62.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.62.2...v2.62.3) (2025-12-10)

**Note:** Version bump only for package cdtn-admin

## [2.62.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.62.1...v2.62.2) (2025-12-10)

### Features

- **npm:** utilisation de l'OIDC pour les packages npm ([#1617](https://github.com/SocialGouv/cdtn-admin/issues/1617)) ([db33ce5](https://github.com/SocialGouv/cdtn-admin/commit/db33ce58e51a5db1c32c933b0a2fcf08594ec180))

## [2.62.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.62.0...v2.62.1) (2025-12-10)

### Bug Fixes

- **dataset:** update suggestions file ([#1613](https://github.com/SocialGouv/cdtn-admin/issues/1613)) ([38f5439](https://github.com/SocialGouv/cdtn-admin/commit/38f5439f665272aeb5ee2ed3d376eb94dacab75b))

# [2.62.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.61.0...v2.62.0) (2025-12-02)

### Bug Fixes

- **prettier:** add formater at the root of the project + add verification of the ci that formatting is respecting ([#1610](https://github.com/SocialGouv/cdtn-admin/issues/1610)) ([d8c74ec](https://github.com/SocialGouv/cdtn-admin/commit/d8c74ecc63b8f0c8bd9b8cde3e8d26884e180783))

### Features

- **themes:** mise à jour des icones des thèmes ([#1614](https://github.com/SocialGouv/cdtn-admin/issues/1614)) ([1ad457c](https://github.com/SocialGouv/cdtn-admin/commit/1ad457c39cecabe09c705bc480aedcb655ff8a6a))

# [2.61.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.60.0...v2.61.0) (2025-11-14)

### Features

- **infographic:** ajout des documents liés aux infographies ([#1609](https://github.com/SocialGouv/cdtn-admin/issues/1609)) ([4ffb581](https://github.com/SocialGouv/cdtn-admin/commit/4ffb5817585966d905e47e52e04c6ac8756bed1b))

# [2.60.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.59.0...v2.60.0) (2025-11-07)

### Features

- **infographic:** ajout des infographies aux alertes ([#1608](https://github.com/SocialGouv/cdtn-admin/issues/1608)) ([f33f2b4](https://github.com/SocialGouv/cdtn-admin/commit/f33f2b4fca5f05d760d18226f1c06596c04b06d2))
- **infographic:** ajout des références sur les infographies ([#1607](https://github.com/SocialGouv/cdtn-admin/issues/1607)) ([c611ebb](https://github.com/SocialGouv/cdtn-admin/commit/c611ebb989adcec43dcaa759832873c4863bd6bc))

# [2.59.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.58.5...v2.59.0) (2025-10-30)

### Bug Fixes

- **dependency:** utilisation de la librairie utils du frontend ([#1603](https://github.com/SocialGouv/cdtn-admin/issues/1603)) ([a0a2d10](https://github.com/SocialGouv/cdtn-admin/commit/a0a2d10b65dd1dd865ad4ece44bd47778784cd96))
- **release:** downgrade prettier en version 2 (compatibilité avec lerna) ([5da58f0](https://github.com/SocialGouv/cdtn-admin/commit/5da58f05ba32c9565bb24d64cbc92c7b95f09ab0))

### Features

- **alerting:** recevoir des alertes sur les références des simulateurs ([#1602](https://github.com/SocialGouv/cdtn-admin/issues/1602)) ([a306385](https://github.com/SocialGouv/cdtn-admin/commit/a30638543233d66c6d030b557a467c1b00d1d378))
- **infographic:** implementation des pages infographies ([#1604](https://github.com/SocialGouv/cdtn-admin/issues/1604)) ([b73a5f7](https://github.com/SocialGouv/cdtn-admin/commit/b73a5f7b6a465b0cd73d5f4d3bae21f9ddccd085))
- **node:** upgrade to v24 ([#1601](https://github.com/SocialGouv/cdtn-admin/issues/1601)) ([9e4350c](https://github.com/SocialGouv/cdtn-admin/commit/9e4350cf1df72bff066ab92733bef60f1b684b10))

## [2.58.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.58.4...v2.58.5) (2025-10-15)

### Bug Fixes

- **naming:** remplacement de service-public.fr par service-public.gouv.fr ([#1596](https://github.com/SocialGouv/cdtn-admin/issues/1596)) ([3fe6b62](https://github.com/SocialGouv/cdtn-admin/commit/3fe6b6237443cfdd45e3eed2e585351847017ad0))

### Features

- ajout du script de migration des other ref vers kali ref ([#1594](https://github.com/SocialGouv/cdtn-admin/issues/1594)) ([6a6797d](https://github.com/SocialGouv/cdtn-admin/commit/6a6797d412d062e489862e9f20654ee59eb252b9))

## [2.58.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.58.3...v2.58.4) (2025-09-09)

### Bug Fixes

- migration title ([#1593](https://github.com/SocialGouv/cdtn-admin/issues/1593)) ([688e0e5](https://github.com/SocialGouv/cdtn-admin/commit/688e0e5373149184a76db4407d1a375e987b818c))

## [2.58.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.58.2...v2.58.3) (2025-09-08)

### Bug Fixes

- convertir les tag hn vers title et sub-title ([#1591](https://github.com/SocialGouv/cdtn-admin/issues/1591)) ([464a413](https://github.com/SocialGouv/cdtn-admin/commit/464a413937b9482580c236462d41f6f8e96aa0f2))
- copier coller references contenant une ancre ([#1592](https://github.com/SocialGouv/cdtn-admin/issues/1592)) ([42e138e](https://github.com/SocialGouv/cdtn-admin/commit/42e138eb4badc335bda632a932be17266cf93799))

## [2.58.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.58.1...v2.58.2) (2025-08-29)

### Bug Fixes

- **sitemap:** passage au format ISO de la date ([#1590](https://github.com/SocialGouv/cdtn-admin/issues/1590)) ([be89bee](https://github.com/SocialGouv/cdtn-admin/commit/be89beec236e22697ccca350578475892d401fbc))

## [2.58.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.58.0...v2.58.1) (2025-08-21)

### Bug Fixes

- bug de l'affichage du libellé supprimé dans la sélection de contenu ([#1589](https://github.com/SocialGouv/cdtn-admin/issues/1589)) ([4f6f9df](https://github.com/SocialGouv/cdtn-admin/commit/4f6f9dfd17b53e87806711db0acd1dbec2339e5d))

# [2.58.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.57.6...v2.58.0) (2025-08-01)

### Bug Fixes

- add anonymization of contrib comments ([#1571](https://github.com/SocialGouv/cdtn-admin/issues/1571)) ([84e3694](https://github.com/SocialGouv/cdtn-admin/commit/84e3694ca1c218d969e9423f7f483f8c9d6346f3))
- lien 404 sur les alertes ([#1585](https://github.com/SocialGouv/cdtn-admin/issues/1585)) ([e250057](https://github.com/SocialGouv/cdtn-admin/commit/e2500573ca46dd37ed6e27647f4f136968929c00))

### Features

- **contribution:** ajout d'un message block sur les contributions ([#1587](https://github.com/SocialGouv/cdtn-admin/issues/1587)) ([38e85be](https://github.com/SocialGouv/cdtn-admin/commit/38e85bec13f53a80ff76a8bbb7c4e10dd8b8c971))
- **infographie:** ajout d'un titre pour gérer les alt ([#1586](https://github.com/SocialGouv/cdtn-admin/issues/1586)) ([1b76f48](https://github.com/SocialGouv/cdtn-admin/commit/1b76f48543270200d76221a47d3c2fa396e518fb))

## [2.57.6](https://github.com/SocialGouv/cdtn-admin/compare/v2.57.5...v2.57.6) (2025-07-02)

### Bug Fixes

- **ci:** build prod ([ee23aa7](https://github.com/SocialGouv/cdtn-admin/commit/ee23aa72d3861fcb287d4fa0f269aa21063c7cf2))

## [2.57.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.57.4...v2.57.5) (2025-07-02)

### Bug Fixes

- **ci:** subdomain typo ([715b73b](https://github.com/SocialGouv/cdtn-admin/commit/715b73b8182d9f536f3b93ba3ad484a810db21f2))

## [2.57.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.57.3...v2.57.4) (2025-06-30)

### Bug Fixes

- buildkit in gh ([#1577](https://github.com/SocialGouv/cdtn-admin/issues/1577)) ([fa1fcbe](https://github.com/SocialGouv/cdtn-admin/commit/fa1fcbe26fa3139be5ebb22e1de556c8e85c1cb3))

### Features

- update github token ([#1583](https://github.com/SocialGouv/cdtn-admin/issues/1583)) ([c2fd8ea](https://github.com/SocialGouv/cdtn-admin/commit/c2fd8ea85678b883199144f4c1301cf71769d90a))

## [2.57.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.57.2...v2.57.3) (2025-05-23)

### Bug Fixes

- mise à jour du title de la contribution à la publication ([#1575](https://github.com/SocialGouv/cdtn-admin/issues/1575)) ([4f9b952](https://github.com/SocialGouv/cdtn-admin/commit/4f9b95254c405ccd1ec7605442e14ca85acd96b9))
- support des tableaux dans le type KeysToCamelCase ([#1576](https://github.com/SocialGouv/cdtn-admin/issues/1576)) ([3d41e65](https://github.com/SocialGouv/cdtn-admin/commit/3d41e651acecdff8f2e274766cbe0a588cc76e63))

## [2.57.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.57.1...v2.57.2) (2025-05-06)

### Bug Fixes

- **package.json:** maj sécurité pour next ([#1573](https://github.com/SocialGouv/cdtn-admin/issues/1573)) ([406be30](https://github.com/SocialGouv/cdtn-admin/commit/406be302da301dbeb6b0093dd482f26dba7db293))

### Features

- ajout du nouvelle outils duerp ([#1569](https://github.com/SocialGouv/cdtn-admin/issues/1569)) ([8ca8dd9](https://github.com/SocialGouv/cdtn-admin/commit/8ca8dd99cdbc9fb4e9d55ba94d5d54d15ead6397))

## [2.57.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.57.0...v2.57.1) (2025-05-05)

### Bug Fixes

- retirer message d'erreur de thème manquant lorsque contrib va être dépublier ([#1572](https://github.com/SocialGouv/cdtn-admin/issues/1572)) ([7cb2953](https://github.com/SocialGouv/cdtn-admin/commit/7cb29531994f21791896e9bdffe88ca63a583edc))

# [2.57.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.56.2...v2.57.0) (2025-04-24)

### Features

- mise à jour du type des outils ([#1568](https://github.com/SocialGouv/cdtn-admin/issues/1568)) ([7a271be](https://github.com/SocialGouv/cdtn-admin/commit/7a271be9a61514d4353dbf9f13ce778881dd6b21))

## [2.56.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.56.1...v2.56.2) (2025-04-04)

### Bug Fixes

- articles en doublons dans la CC 0843 ([#1565](https://github.com/SocialGouv/cdtn-admin/issues/1565)) ([486b09c](https://github.com/SocialGouv/cdtn-admin/commit/486b09c1bb58bd78adc83540f95fadf9d19f00ae))
- bug admin cle etrangere bloquant le publish ([#1564](https://github.com/SocialGouv/cdtn-admin/issues/1564)) ([381d8cf](https://github.com/SocialGouv/cdtn-admin/commit/381d8cf6f25cbecd0e09f2a3c26d165b7fbce197))

## [2.56.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.56.0...v2.56.1) (2025-03-28)

### Bug Fixes

- **contributions:** mauvais selector sur les img des infographies ([#1557](https://github.com/SocialGouv/cdtn-admin/issues/1557)) ([c67a5da](https://github.com/SocialGouv/cdtn-admin/commit/c67a5da436359e1a2a489a7d4c9d0bd8b233f43f))
- **pages-infos:** problème de sauvegarde des contenus `Dossier licenciement` ([#1560](https://github.com/SocialGouv/cdtn-admin/issues/1560)) ([e82fa1d](https://github.com/SocialGouv/cdtn-admin/commit/e82fa1d052ee9c23ec97ed1c8420b63f80aedbbd))

# [2.56.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.55.1...v2.56.0) (2025-02-19)

### Bug Fixes

- **sonarcloud:** code duplication alert due to sql and migration [#1556](https://github.com/SocialGouv/cdtn-admin/issues/1556) ([539e3fd](https://github.com/SocialGouv/cdtn-admin/commit/539e3fd53e331159dced2d9fb941bf8c36958991))

### Features

- **contributions:** ajouter des infographies ([#1544](https://github.com/SocialGouv/cdtn-admin/issues/1544)) ([00ae218](https://github.com/SocialGouv/cdtn-admin/commit/00ae21823362747025868b91db8c992ab252e972))

## [2.55.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.55.0...v2.55.1) (2025-02-06)

### Bug Fixes

- **client:** use the default node `fetch` for `gqlClient` ([#1551](https://github.com/SocialGouv/cdtn-admin/issues/1551)) ([8190187](https://github.com/SocialGouv/cdtn-admin/commit/8190187242d11418895150cfdc2b3566aa0e7cb8))

# [2.55.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.54.3...v2.55.0) (2025-02-06)

### Features

- **deps:** upgrade `urql` ([#1550](https://github.com/SocialGouv/cdtn-admin/issues/1550)) ([831786b](https://github.com/SocialGouv/cdtn-admin/commit/831786bb37c7b0950b130c5fb8ab090732740c5c))

## [2.54.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.54.2...v2.54.3) (2025-02-06)

### Bug Fixes

- **logs:** ajout de log sur la fonction `initDocAvailabity` [#1549](https://github.com/SocialGouv/cdtn-admin/issues/1549) ([f88f37e](https://github.com/SocialGouv/cdtn-admin/commit/f88f37ef622436f830c4e8dbc96caf989c526f0e))

## [2.54.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.54.1...v2.54.2) (2025-02-05)

### Bug Fixes

- **production:** increase perfs on `hasura` ([#1548](https://github.com/SocialGouv/cdtn-admin/issues/1548)) ([0856e83](https://github.com/SocialGouv/cdtn-admin/commit/0856e83ce9998348d9380cb6cdcaee1b9999b635))

## [2.54.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.54.0...v2.54.1) (2025-02-05)

### Bug Fixes

- **performance:** set better perf for cnpg-cluster ([#1546](https://github.com/SocialGouv/cdtn-admin/issues/1546)) ([29abd83](https://github.com/SocialGouv/cdtn-admin/commit/29abd832b73a423c6393fd0fe9b32e9b4dd500dd))

# [2.54.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.53.0...v2.54.0) (2025-02-03)

### Bug Fixes

- add ingester timeout ([#1528](https://github.com/SocialGouv/cdtn-admin/issues/1528)) ([d73a2ee](https://github.com/SocialGouv/cdtn-admin/commit/d73a2ee911d80a79b71b46061fd797a1fdbfba95))
- **ci-cd:** use token-bureau ([#1521](https://github.com/SocialGouv/cdtn-admin/issues/1521)) ([a6e9482](https://github.com/SocialGouv/cdtn-admin/commit/a6e9482f7d9bf264341e9b84a80c57ee4d0fb19d))
- **ci:** gh token ([f8c5b37](https://github.com/SocialGouv/cdtn-admin/commit/f8c5b3739d201eb48e97f4e9c9e497de22b2c133))
- **contributions:** remettre les titres des contribs avec le nom de la question pour afficher dans le front le nom de la CC dans le h1 ([#1530](https://github.com/SocialGouv/cdtn-admin/issues/1530)) ([9d88c04](https://github.com/SocialGouv/cdtn-admin/commit/9d88c041454855b6ef0dd29c1ea6fcca22be623c))
- **deps:** update all dependencies ([#765](https://github.com/SocialGouv/cdtn-admin/issues/765)) ([d91b03c](https://github.com/SocialGouv/cdtn-admin/commit/d91b03c54600baa58297923fd608bbcd39c8031b))
- permettre le réordonnancement dans les pages infos ([#1532](https://github.com/SocialGouv/cdtn-admin/issues/1532)) ([0cfd6b3](https://github.com/SocialGouv/cdtn-admin/commit/0cfd6b3401f4367f4460fb00c0c5b852ec54fa7b))
- **readme:** remove information about default password ([#1517](https://github.com/SocialGouv/cdtn-admin/issues/1517)) ([9a53b92](https://github.com/SocialGouv/cdtn-admin/commit/9a53b927a351e58e11694e2ee45807f005a612de))
- **ressources:** augmenter les ressources de PG pour preprod ([#1543](https://github.com/SocialGouv/cdtn-admin/issues/1543)) ([609e7bd](https://github.com/SocialGouv/cdtn-admin/commit/609e7bd2a13d5e1fdecc23343e6b638c9d2e57fa))

### Features

- ajouter une nouvelle contribution ([#1524](https://github.com/SocialGouv/cdtn-admin/issues/1524)) ([ec323b9](https://github.com/SocialGouv/cdtn-admin/commit/ec323b9db632d43fcc277266549096b92093a80a))
- **contribution:** ajout des contributions conventionnelles dans la liste des documents ([#1539](https://github.com/SocialGouv/cdtn-admin/issues/1539)) ([effc719](https://github.com/SocialGouv/cdtn-admin/commit/effc7195659c94aacd3dba6cfefe9f3ea8efa0b5))
- **contribution:** renommer la question ([#1529](https://github.com/SocialGouv/cdtn-admin/issues/1529)) ([46c2792](https://github.com/SocialGouv/cdtn-admin/commit/46c2792b840073dbd3038d25f2f543a2680f97cf))
- **contributions:** autoriser les tableaux dans des accordéons ([#1538](https://github.com/SocialGouv/cdtn-admin/issues/1538)) ([de0a89d](https://github.com/SocialGouv/cdtn-admin/commit/de0a89d42c2a4a31d47b512cad9ba035b748f0e5))
- export contribution base type ([#1527](https://github.com/SocialGouv/cdtn-admin/issues/1527)) ([24433af](https://github.com/SocialGouv/cdtn-admin/commit/24433af3b317887b1dea0f8cfc56abb06c37bf92))
- mise à jour du password de l'admin en dev ([#1523](https://github.com/SocialGouv/cdtn-admin/issues/1523)) ([15b4631](https://github.com/SocialGouv/cdtn-admin/commit/15b46317d4d053b792044a85d964ec4758f60e86))

# [2.53.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.52.3...v2.53.0) (2024-12-18)

### Features

- **information:** utilisation de tiptap sur les pages infos ([#1515](https://github.com/SocialGouv/cdtn-admin/issues/1515)) ([0eac658](https://github.com/SocialGouv/cdtn-admin/commit/0eac658c3e535f293a0e847f307d2e3dc3fb6667))

## [2.52.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.52.2...v2.52.3) (2024-12-09)

### Bug Fixes

- **articles liés des fiches MT:** exclusion des split articles les sections avec titre vides et les références juridiques ([#1510](https://github.com/SocialGouv/cdtn-admin/issues/1510)) ([415e918](https://github.com/SocialGouv/cdtn-admin/commit/415e918107f165926f603b699b421f7d4f0b93b7))
- **glossary:** correction des `&nbsp;` sur la reconnaissance des mots ([a1ceb18](https://github.com/SocialGouv/cdtn-admin/commit/a1ceb181e23635cff06aeb973808a0604c686d89))

## [2.52.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.52.1...v2.52.2) (2024-11-28)

### Bug Fixes

- cron oblik min resources ([#1507](https://github.com/SocialGouv/cdtn-admin/issues/1507)) ([b11d2fc](https://github.com/SocialGouv/cdtn-admin/commit/b11d2fc046e435ace20abfcb7b0bdcb0954c43a9))
- **fiche SP:** ne plus afficher en bas de page les liens "Voir aussi", "Pour en savoir plus" et "Service en ligne" ([#1508](https://github.com/SocialGouv/cdtn-admin/issues/1508)) ([f824cf3](https://github.com/SocialGouv/cdtn-admin/commit/f824cf3b1c415bb309a976e0197a1406ee1df1db))

## [2.52.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.52.0...v2.52.1) (2024-11-05)

### Bug Fixes

- **contributions:** correction des contributions avec une fiche SP ([#1501](https://github.com/SocialGouv/cdtn-admin/issues/1501)) ([908d73c](https://github.com/SocialGouv/cdtn-admin/commit/908d73c61e857d10a5194eec3809c002278b8c98))
- **ip:** update IP Caro ([#1503](https://github.com/SocialGouv/cdtn-admin/issues/1503)) ([d724073](https://github.com/SocialGouv/cdtn-admin/commit/d72407319155a62dde25a228cc22b02eb01b04a5))

# [2.52.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.51.0...v2.52.0) (2024-10-31)

### Bug Fixes

- augmentation du timeout pour l'action publish-all ([#1499](https://github.com/SocialGouv/cdtn-admin/issues/1499)) ([964ffd3](https://github.com/SocialGouv/cdtn-admin/commit/964ffd3abd8795a66b7bb68c1ee59bbd871bbeca))

### Features

- disable glossary on fiches MT ([#1497](https://github.com/SocialGouv/cdtn-admin/issues/1497)) ([1db4113](https://github.com/SocialGouv/cdtn-admin/commit/1db4113b148ab046e9e4fe553e9daef64bd80457))

# [2.51.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.50.4...v2.51.0) (2024-10-29)

### Bug Fixes

- **types:** export des types modeles-de-courriers ([#1498](https://github.com/SocialGouv/cdtn-admin/issues/1498)) ([abb954f](https://github.com/SocialGouv/cdtn-admin/commit/abb954f80943d0656b5c50fb712c2e514dcaec4a))

### Features

- add publish function on list ([#1473](https://github.com/SocialGouv/cdtn-admin/issues/1473)) ([2a4808d](https://github.com/SocialGouv/cdtn-admin/commit/2a4808d6d520fcedbdecd8869ad3a691645d1ba2))

## [2.50.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.50.3...v2.50.4) (2024-10-16)

### Bug Fixes

- **types:** ajout du fait que les outils peuvent être de type `EXTERNALS` ([#1494](https://github.com/SocialGouv/cdtn-admin/issues/1494)) ([df27265](https://github.com/SocialGouv/cdtn-admin/commit/df2726579b1ce6dbf988a3a356ba4fc9004c8627))

## [2.50.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.50.2...v2.50.3) (2024-10-16)

### Bug Fixes

- **types:** ajout d'une description sur le type de base ([#1493](https://github.com/SocialGouv/cdtn-admin/issues/1493)) ([c29b377](https://github.com/SocialGouv/cdtn-admin/commit/c29b377b17a6cd9df306cff4a05084a03b82329c))

## [2.50.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.50.1...v2.50.2) (2024-10-16)

### Bug Fixes

- remove azure config ([#1488](https://github.com/SocialGouv/cdtn-admin/issues/1488)) ([6d8c185](https://github.com/SocialGouv/cdtn-admin/commit/6d8c185569b7effa4a513d40e1dc457c57a9dfb5))
- **types:** modification de types pour l'intégration de la page home ([#1491](https://github.com/SocialGouv/cdtn-admin/issues/1491)) ([2f3e251](https://github.com/SocialGouv/cdtn-admin/commit/2f3e251b7f50b3e741c42a623c695fb6879cf7cd))
- **types:** utilisation de `cdtn-utils` au lieu de `cdtn-source` qui n'est plus d'actualité ([#1492](https://github.com/SocialGouv/cdtn-admin/issues/1492)) ([8858db4](https://github.com/SocialGouv/cdtn-admin/commit/8858db4294b4d9092f514b4dbf87943ae8bd2abe))

## [2.50.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.50.0...v2.50.1) (2024-10-07)

### Bug Fixes

- ajout des types manquants fiches MT + article du CDT ([#1484](https://github.com/SocialGouv/cdtn-admin/issues/1484)) ([9ad877b](https://github.com/SocialGouv/cdtn-admin/commit/9ad877b09e4746146fca77194e4ba9d2cb6cebd9))
- **convention collectives:** fix de la generation du slug pour les CC qui sont créés ([#1486](https://github.com/SocialGouv/cdtn-admin/issues/1486)) ([061e7da](https://github.com/SocialGouv/cdtn-admin/commit/061e7da467caca4c3c749c00943daddda76f9d40))
- liveness probe ([#1482](https://github.com/SocialGouv/cdtn-admin/issues/1482)) ([277c32c](https://github.com/SocialGouv/cdtn-admin/commit/277c32c4c44be2633591ec29d1a367edbd225d64))

# [2.50.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.49.4...v2.50.0) (2024-10-02)

### Bug Fixes

- alerts dares ([#1481](https://github.com/SocialGouv/cdtn-admin/issues/1481)) ([28ee2ea](https://github.com/SocialGouv/cdtn-admin/commit/28ee2ea5b381942648cb028d853f245a67da1f99))
- ne pas afficher les contribs personnalisées ([#1479](https://github.com/SocialGouv/cdtn-admin/issues/1479)) ([f7f0d8a](https://github.com/SocialGouv/cdtn-admin/commit/f7f0d8a66966756d878817f754525f7b27ccd33c))

### Features

- **anonymisation:** anonymiser les utiliseurs quand on le supprime en mettant leur initiales ([#1480](https://github.com/SocialGouv/cdtn-admin/issues/1480)) ([831c37a](https://github.com/SocialGouv/cdtn-admin/commit/831c37a3d5cf9adc4a644bcf566161d2b4492289))

## [2.49.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.49.3...v2.49.4) (2024-09-26)

### Bug Fixes

- ne pas afficher les contribs personnalisées ([#1478](https://github.com/SocialGouv/cdtn-admin/issues/1478)) ([cfd1c8e](https://github.com/SocialGouv/cdtn-admin/commit/cfd1c8eb98ebb67a3741cf3bd49ea6b2bdabfc92))

## [2.49.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.49.2...v2.49.3) (2024-09-23)

### Bug Fixes

- augmente la taille autorisée pour glossariser un contenu ([#1476](https://github.com/SocialGouv/cdtn-admin/issues/1476)) ([d1d850e](https://github.com/SocialGouv/cdtn-admin/commit/d1d850ef2b6c3b54239a57239a1696c72a603e56))
- back to main nodepool ([#1474](https://github.com/SocialGouv/cdtn-admin/issues/1474)) ([fa4294d](https://github.com/SocialGouv/cdtn-admin/commit/fa4294db291ad036e1245db11801317cde39d84d))

## [2.49.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.49.1...v2.49.2) (2024-09-18)

### Bug Fixes

- **alert:** ne pas utiliser le base pour générer l'url des CCs ([#1469](https://github.com/SocialGouv/cdtn-admin/issues/1469)) ([3ffaf96](https://github.com/SocialGouv/cdtn-admin/commit/3ffaf964b4c969814636f08a2bfc5ee60b382f12))
- dedicated nodepool ([#1465](https://github.com/SocialGouv/cdtn-admin/issues/1465)) ([7110107](https://github.com/SocialGouv/cdtn-admin/commit/71101075512f4a6768ce0d5a01c3cd21e582f399))

## [2.49.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.49.0...v2.49.1) (2024-09-04)

### Bug Fixes

- correction et ajout de certains types manquants ([#1464](https://github.com/SocialGouv/cdtn-admin/issues/1464)) ([78cce2a](https://github.com/SocialGouv/cdtn-admin/commit/78cce2a81dca58be18ae12cfea3c0d15d76709bf))

# [2.49.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.48.1...v2.49.0) (2024-08-22)

### Bug Fixes

- droit sur l'aggregation de la table documents ([#1461](https://github.com/SocialGouv/cdtn-admin/issues/1461)) ([6081104](https://github.com/SocialGouv/cdtn-admin/commit/6081104920e1a5decbca431d3fa4169ebbe02050))
- **sql:** add down for hasura `display_date` property ([#1462](https://github.com/SocialGouv/cdtn-admin/issues/1462)) ([d24e4ca](https://github.com/SocialGouv/cdtn-admin/commit/d24e4ca51e57fc9209fcce8971fdc6e660527478))

### Features

- **contenus:** ajout d'une date ([#1458](https://github.com/SocialGouv/cdtn-admin/issues/1458)) ([05a90c9](https://github.com/SocialGouv/cdtn-admin/commit/05a90c9419cd706b33f900d12922efd7afa1e68f))

## [2.48.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.48.0...v2.48.1) (2024-08-19)

### Bug Fixes

- **types:** set metadata to main contribution document ([#1459](https://github.com/SocialGouv/cdtn-admin/issues/1459)) ([ff69641](https://github.com/SocialGouv/cdtn-admin/commit/ff6964177d251f31be711f79890114e712ef56e4))

# [2.48.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.47.2...v2.48.0) (2024-08-19)

### Bug Fixes

- **export-es:** affichage des documents qui ont été mis à jour dans la popup ([#1454](https://github.com/SocialGouv/cdtn-admin/issues/1454)) ([0e3efe0](https://github.com/SocialGouv/cdtn-admin/commit/0e3efe0afd89f05279882b04e01f5c4da483d901)), closes [#1457](https://github.com/SocialGouv/cdtn-admin/issues/1457)

### Features

- **contribution:** ajout d'un titre pour le SEO ([#1456](https://github.com/SocialGouv/cdtn-admin/issues/1456)) ([c471b66](https://github.com/SocialGouv/cdtn-admin/commit/c471b66d9de0406e3bbe3697dbf48acf72d51e62))

## [2.47.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.47.1...v2.47.2) (2024-08-07)

### Bug Fixes

- dedicated prod nodepool ([#1455](https://github.com/SocialGouv/cdtn-admin/issues/1455)) ([7e49717](https://github.com/SocialGouv/cdtn-admin/commit/7e49717f90a31cfd979dffbfb7e2075ab2a4281a))

## [2.47.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.47.0...v2.47.1) (2024-07-24)

### Features

- **tools:** mise en prod de l'outil d'indemnité de rupture conventionnelle ([#1450](https://github.com/SocialGouv/cdtn-admin/issues/1450)) ([c0ad13e](https://github.com/SocialGouv/cdtn-admin/commit/c0ad13e71d1a48a891156ef08d85f108a31af504))

# [2.47.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.46.7...v2.47.0) (2024-07-16)

### Features

- **contributions:** sauvegarde de la date de mise à jour des contribs ([#1448](https://github.com/SocialGouv/cdtn-admin/issues/1448)) ([0195d8e](https://github.com/SocialGouv/cdtn-admin/commit/0195d8eb6afa9e32dd901315b70339abe93d0f1b))

## [2.46.7](https://github.com/SocialGouv/cdtn-admin/compare/v2.46.6...v2.46.7) (2024-07-12)

### Bug Fixes

- **message:** affichage des messages de l'export en fonction de l'env ([#1449](https://github.com/SocialGouv/cdtn-admin/issues/1449)) ([be6520f](https://github.com/SocialGouv/cdtn-admin/commit/be6520f0123c1c90a65df7623de4b827d1259538))

## [2.46.6](https://github.com/SocialGouv/cdtn-admin/compare/v2.46.5...v2.46.6) (2024-07-11)

### Features

- update ips ([#1447](https://github.com/SocialGouv/cdtn-admin/issues/1447)) ([c4d16c5](https://github.com/SocialGouv/cdtn-admin/commit/c4d16c52ce11d1315e83fc9c0ce9911261d240af))

## [2.46.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.46.4...v2.46.5) (2024-07-11)

### Bug Fixes

- **export:** correction de l'erreur d'affichage ([#1443](https://github.com/SocialGouv/cdtn-admin/issues/1443)) ([3f32c4c](https://github.com/SocialGouv/cdtn-admin/commit/3f32c4cba0e60b5bc8171b786901f418713cc49e))

### Features

- update ips ([#1446](https://github.com/SocialGouv/cdtn-admin/issues/1446)) ([cd7ced5](https://github.com/SocialGouv/cdtn-admin/commit/cd7ced5a3bf58d852e965c1825608dca6595f496))

## [2.46.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.46.3...v2.46.4) (2024-07-05)

### Bug Fixes

- **agreements:** mise à jour du slug de la convention collective 7026 ([#1440](https://github.com/SocialGouv/cdtn-admin/issues/1440)) ([83351b1](https://github.com/SocialGouv/cdtn-admin/commit/83351b1fd98accfd47893648618780792adc355e))

## [2.46.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.46.2...v2.46.3) (2024-07-04)

### Bug Fixes

- values ([f9acfac](https://github.com/SocialGouv/cdtn-admin/commit/f9acfacc4bb61de46c5fbcc3303b533032eac139))

## [2.46.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.46.1...v2.46.2) (2024-07-04)

### Bug Fixes

- cdtn-admin update resources ([#1438](https://github.com/SocialGouv/cdtn-admin/issues/1438)) ([9ebda48](https://github.com/SocialGouv/cdtn-admin/commit/9ebda488e4b46a42c07f4dba95ae2a2726d23b34))
- **convention-collectives:** texte plus clair pour la dialog de confirmation de suppression de la CC ([#1433](https://github.com/SocialGouv/cdtn-admin/issues/1433)) ([1f7a4ba](https://github.com/SocialGouv/cdtn-admin/commit/1f7a4ba2b5994986e0181e0f0f4a7b03d548febe))

## [2.46.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.46.0...v2.46.1) (2024-06-27)

### Bug Fixes

- dedicated nodepool for app chart ([#1434](https://github.com/SocialGouv/cdtn-admin/issues/1434)) ([a75add5](https://github.com/SocialGouv/cdtn-admin/commit/a75add53fd202295705a413e7c6c262d6aed8886))
- new github token ([#1435](https://github.com/SocialGouv/cdtn-admin/issues/1435)) ([3397a8f](https://github.com/SocialGouv/cdtn-admin/commit/3397a8f3ed548406b124fc5b6f85d66477dd791a))

# [2.46.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.45.0...v2.46.0) (2024-06-24)

### Bug Fixes

- **config:** exlude from sonarcloud tests and mocks ([67b3d5a](https://github.com/SocialGouv/cdtn-admin/commit/67b3d5ab740f1e0d53749f9a351308bc8d5bbe1f))

### Features

- 1406 contrib affichage des status sur ladmin ([#1425](https://github.com/SocialGouv/cdtn-admin/issues/1425)) ([9f63a2a](https://github.com/SocialGouv/cdtn-admin/commit/9f63a2a53c935e67f8153ee551eb252b22eeadfe))
- **loader:** ajout d'un loader à la place du bouton lorsque l'on publie un document ([#1432](https://github.com/SocialGouv/cdtn-admin/issues/1432)) ([859a0c9](https://github.com/SocialGouv/cdtn-admin/commit/859a0c944972bc143ce99378a63cd59ce7dd0462))
- **search:** remove usage of NLP to search document ([#1426](https://github.com/SocialGouv/cdtn-admin/issues/1426)) ([4f76e37](https://github.com/SocialGouv/cdtn-admin/commit/4f76e37d9d3ac34a70f041aa5946b72e8cc3fd36))

# [2.45.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.44.2...v2.45.0) (2024-06-18)

### Bug Fixes

- **alert-cli:** dares xlsx are unaccessible ([#1422](https://github.com/SocialGouv/cdtn-admin/issues/1422)) ([0b550b3](https://github.com/SocialGouv/cdtn-admin/commit/0b550b3d12eaf92e40957545f5f0e6da197e0824))
- **alerting:** urls correctes des fiches SP dans les alerts ([#1420](https://github.com/SocialGouv/cdtn-admin/issues/1420)) ([5534aa3](https://github.com/SocialGouv/cdtn-admin/commit/5534aa3eddc8098a4884a69c7006d4270531edee))
- **infra:** suppression du paramètre de timezone non utilisé ([#1430](https://github.com/SocialGouv/cdtn-admin/issues/1430)) ([534f960](https://github.com/SocialGouv/cdtn-admin/commit/534f960a0725c066ccfa52b38835e01ff17dfbeb))
- **ingester:** utilisation d'un `pmap` pour le glossaire afin d'éviter n-appels en parallèle ([#1431](https://github.com/SocialGouv/cdtn-admin/issues/1431)) ([ceabb16](https://github.com/SocialGouv/cdtn-admin/commit/ceabb16a0f8e7069ae1b85aead2a8d57e99e05bc))
- **performance:** set minimal cpu for `export` service ([#1427](https://github.com/SocialGouv/cdtn-admin/issues/1427)) ([b2b82f3](https://github.com/SocialGouv/cdtn-admin/commit/b2b82f35329cee65b71f134746117f2a9d8cc573))

### Features

- affichage date export + fix erreur ([#1403](https://github.com/SocialGouv/cdtn-admin/issues/1403)) ([1609584](https://github.com/SocialGouv/cdtn-admin/commit/16095847424ae86a64254116ac232533c427ff45))
- **glossary:** from export to publish ([#1424](https://github.com/SocialGouv/cdtn-admin/issues/1424)) ([c724fbf](https://github.com/SocialGouv/cdtn-admin/commit/c724fbfe977ace9351ed3d2e4e3556c1b0735946))

## [2.44.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.44.1...v2.44.2) (2024-06-04)

### Bug Fixes

- **cdtn-elasticsearch:** add `vectorizeQuery` to type ([3c18e95](https://github.com/SocialGouv/cdtn-admin/commit/3c18e95b53dc07da3c7c53ca01e500b7338103f3))

## [2.44.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.44.0...v2.44.1) (2024-06-04)

### Bug Fixes

- **cdtn-elasticsearch:** use `console` instead of `logger` ([#1419](https://github.com/SocialGouv/cdtn-admin/issues/1419)) ([f08b17a](https://github.com/SocialGouv/cdtn-admin/commit/f08b17ae7d5c5f607e391b7774cdd272314be1d3))

# [2.44.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.43.0...v2.44.0) (2024-06-04)

### Features

- **elasticsearch:** upgrade to v8 ([#1389](https://github.com/SocialGouv/cdtn-admin/issues/1389)) ([b1f8598](https://github.com/SocialGouv/cdtn-admin/commit/b1f85983fed17123990d9f3c0fc417ea7534c24c))

# [2.43.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.42.8...v2.43.0) (2024-06-04)

### Bug Fixes

- autoscale prod ([#1409](https://github.com/SocialGouv/cdtn-admin/issues/1409)) ([32e2030](https://github.com/SocialGouv/cdtn-admin/commit/32e2030aed88aac2c96b76baba8a2e66292d213b))

### Features

- implement message bloc no cdt ([#1394](https://github.com/SocialGouv/cdtn-admin/issues/1394)) ([305cb46](https://github.com/SocialGouv/cdtn-admin/commit/305cb46e92aa90b09c43575c731245b2bfa75b99))
- **page CC:** affichage seulement des liens vers les contribs sur les pages CC ([#1404](https://github.com/SocialGouv/cdtn-admin/issues/1404)) ([10a11e9](https://github.com/SocialGouv/cdtn-admin/commit/10a11e985fb38b9bfa00cb64c8208d40486dc709))

## [2.42.8](https://github.com/SocialGouv/cdtn-admin/compare/v2.42.7...v2.42.8) (2024-05-28)

### Bug Fixes

- **docs:** ajout de la page sans redirection ([0bf5ec1](https://github.com/SocialGouv/cdtn-admin/commit/0bf5ec1ebada97ccfebad6cba00ae776e3b2ae02))
- **fiches MT:** utilisé le slug du document pour les fiches MT qui sont découpées en section pour de garder toujours le bon slug ([#1402](https://github.com/SocialGouv/cdtn-admin/issues/1402)) ([9e2d2e8](https://github.com/SocialGouv/cdtn-admin/commit/9e2d2e8ceb14d66e2e0ff8dd235ce67a7dc9e8dc))

## [2.42.7](https://github.com/SocialGouv/cdtn-admin/compare/v2.42.6...v2.42.7) (2024-05-23)

### Bug Fixes

- tuile modeles recherche contenant des tags html ([#1396](https://github.com/SocialGouv/cdtn-admin/issues/1396)) ([a042702](https://github.com/SocialGouv/cdtn-admin/commit/a0427027c4d0da5c03101fec1986fb78ddceccf0))

### Features

- **docs:** ajout de page unique pour chaque widget ([#1398](https://github.com/SocialGouv/cdtn-admin/issues/1398)) ([39bf9fb](https://github.com/SocialGouv/cdtn-admin/commit/39bf9fbd0545bf82db8ddea49d79d0438c75482e))
- update wording message bloc ([#1391](https://github.com/SocialGouv/cdtn-admin/issues/1391)) ([28b972e](https://github.com/SocialGouv/cdtn-admin/commit/28b972e0da0b3ee1116a0805e8d1551bd370e583))
- **widget:** ajout d'une page de test pour afficher les widgets ([#1397](https://github.com/SocialGouv/cdtn-admin/issues/1397)) ([daf91f5](https://github.com/SocialGouv/cdtn-admin/commit/daf91f58750e7ede4b1e6762127e9274603e20f2))

## [2.42.6](https://github.com/SocialGouv/cdtn-admin/compare/v2.42.5...v2.42.6) (2024-05-17)

### Bug Fixes

- **contributions:** ajout d'un message texte applicable pour les contributions de la 3239 ([#1386](https://github.com/SocialGouv/cdtn-admin/issues/1386)) ([e26df23](https://github.com/SocialGouv/cdtn-admin/commit/e26df23f63dcbfbbced59b7d1d99639189d4c862))
- **modele:** correction de la création des modèles ([#1393](https://github.com/SocialGouv/cdtn-admin/issues/1393)) ([0a19d55](https://github.com/SocialGouv/cdtn-admin/commit/0a19d5516a952d2a13335056c9f9da75147bda96))

## [2.42.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.42.4...v2.42.5) (2024-05-14)

### Bug Fixes

- **contributions:** écrasement de contribution par d'autres contributions à la publication ([#1390](https://github.com/SocialGouv/cdtn-admin/issues/1390)) ([1f9829c](https://github.com/SocialGouv/cdtn-admin/commit/1f9829cc467075df2969572f490c7936b89c0314))

## [2.42.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.42.3...v2.42.4) (2024-05-14)

### Bug Fixes

- **actions:** upgrade codeql to latest version ([#1384](https://github.com/SocialGouv/cdtn-admin/issues/1384)) ([9a4aa36](https://github.com/SocialGouv/cdtn-admin/commit/9a4aa36dacd0588d29ff726c2e63ec04dcb36596))
- prequalifié sans non publié ([#1387](https://github.com/SocialGouv/cdtn-admin/issues/1387)) ([af8f634](https://github.com/SocialGouv/cdtn-admin/commit/af8f6347582601dc8c8671cd1b99794eebd2f77e))

## [2.42.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.42.2...v2.42.3) (2024-05-07)

### Bug Fixes

- **types:** correction du type `KeysToCamelCase` ([#1383](https://github.com/SocialGouv/cdtn-admin/issues/1383)) ([c18f68d](https://github.com/SocialGouv/cdtn-admin/commit/c18f68d2e6a249fdf96f3864c6091c7bc0528e65))

## [2.42.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.42.1...v2.42.2) (2024-05-07)

### Bug Fixes

- **types:** correction des derniers soucis d'harmonisation avec le frontend ([#1382](https://github.com/SocialGouv/cdtn-admin/issues/1382)) ([a368b99](https://github.com/SocialGouv/cdtn-admin/commit/a368b991c1b90765b1e5d70bcb12e3f420f61dd6))

## [2.42.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.42.0...v2.42.1) (2024-05-03)

### Bug Fixes

- **ingester:** suppression de code lié à la fusion de la méta ([#1378](https://github.com/SocialGouv/cdtn-admin/issues/1378)) ([2c646d1](https://github.com/SocialGouv/cdtn-admin/commit/2c646d1287fd9c0f3d830a459b908ec5ccf08122))
- **types:** set good element to publish it to npm ([#1379](https://github.com/SocialGouv/cdtn-admin/issues/1379)) ([5175336](https://github.com/SocialGouv/cdtn-admin/commit/5175336976779447d110817a0206c614140c72a8))

# [2.42.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.41.6...v2.42.0) (2024-05-03)

### Bug Fixes

- **env:** set base url using build variable ([#1371](https://github.com/SocialGouv/cdtn-admin/issues/1371)) ([ef8b4c5](https://github.com/SocialGouv/cdtn-admin/commit/ef8b4c5ab605f057b6199d61cb08ffcbc5af8975))
- **tools:** ignore in sitemap tools which are `displayTool: false` ([#1377](https://github.com/SocialGouv/cdtn-admin/issues/1377)) ([383b11b](https://github.com/SocialGouv/cdtn-admin/commit/383b11bec746a85ce0a745017fba62775a104be0))

### Features

- **types:** ajout d'un package commun pour les types avec classification entre données fetchées par `hasura` et `elastic` ([#1370](https://github.com/SocialGouv/cdtn-admin/issues/1370)) ([a5c7463](https://github.com/SocialGouv/cdtn-admin/commit/a5c7463670e953418606f0e03c0ed39afc67ce5c))

## [2.41.6](https://github.com/SocialGouv/cdtn-admin/compare/v2.41.5...v2.41.6) (2024-04-29)

### Bug Fixes

- **hasura:** suppression de code `preview` + `webhook` ([#1365](https://github.com/SocialGouv/cdtn-admin/issues/1365)) ([01ba533](https://github.com/SocialGouv/cdtn-admin/commit/01ba533f4f274765bd96803078b0fce56d3b03d5))

### Features

- **rupture-co:** ajout de l'outil de rupture conventionnelle ([#1321](https://github.com/SocialGouv/cdtn-admin/issues/1321)) ([ed8fe76](https://github.com/SocialGouv/cdtn-admin/commit/ed8fe76459c2e0434b5634b4a180a71a660cf99e))

## [2.41.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.41.4...v2.41.5) (2024-04-24)

### Bug Fixes

- **outils de contrib:** nettoyage de fichiers non utilisés ([#1360](https://github.com/SocialGouv/cdtn-admin/issues/1360)) ([740abdd](https://github.com/SocialGouv/cdtn-admin/commit/740abdd37c92e6b2ebb6e4417adae8b8882e8b04))
- remonter les message applicables cc non etendu dans tous les cas ([#1358](https://github.com/SocialGouv/cdtn-admin/issues/1358)) ([33e9ad2](https://github.com/SocialGouv/cdtn-admin/commit/33e9ad29d9d5390f4f7df762e5f68dc40d8d9946))
- **upload:** bug sur l'ajout de l'extension ([#1367](https://github.com/SocialGouv/cdtn-admin/issues/1367)) ([5f94886](https://github.com/SocialGouv/cdtn-admin/commit/5f948869bb445883882588985fd8a21e384a4ed4))

## [2.41.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.41.3...v2.41.4) (2024-04-09)

### Bug Fixes

- **credentials:** set special secret for tipimail ([#1359](https://github.com/SocialGouv/cdtn-admin/issues/1359)) ([e972086](https://github.com/SocialGouv/cdtn-admin/commit/e972086da29feebb189def1799151e427bec4a03))

## [2.41.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.41.2...v2.41.3) (2024-04-09)

### Bug Fixes

- **credentials:** reset secret for www ([065ab80](https://github.com/SocialGouv/cdtn-admin/commit/065ab8025f98e258e46444ae96d2a9e2cf09a214))

## [2.41.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.41.1...v2.41.2) (2024-04-09)

**Note:** Version bump only for package cdtn-admin

## [2.41.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.41.0...v2.41.1) (2024-04-05)

### Bug Fixes

- **alert:** passer directement le token dans l'URL pour contacter le site MT ([#1357](https://github.com/SocialGouv/cdtn-admin/issues/1357)) ([4486e8f](https://github.com/SocialGouv/cdtn-admin/commit/4486e8ff6fb226c97500698734345bac81c1de97))

# [2.41.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.40.2...v2.41.0) (2024-04-04)

### Features

- desinstaller les anciennes contributions de l'admin ([#1326](https://github.com/SocialGouv/cdtn-admin/issues/1326)) ([917574c](https://github.com/SocialGouv/cdtn-admin/commit/917574c135f3f74ae445d2b10ca5eb21375787b7))

## [2.40.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.40.1...v2.40.2) (2024-04-04)

### Bug Fixes

- **export:** ajout des éléments liés aux outils sur les préqualifiés ([#1352](https://github.com/SocialGouv/cdtn-admin/issues/1352)) ([1fedf81](https://github.com/SocialGouv/cdtn-admin/commit/1fedf816282c29ff8ea09254a1f5eb91419c9c2b))

## [2.40.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.40.0...v2.40.1) (2024-04-03)

### Bug Fixes

- **contribution:** ne pas placer dans une alerte un tableau à la copie ([#1338](https://github.com/SocialGouv/cdtn-admin/issues/1338)) ([09d04fd](https://github.com/SocialGouv/cdtn-admin/commit/09d04fd864ff4e5bbf735ea84f0851561fb769ce))
- **export:** correctif rapide pour la mise en prod des données ([#1349](https://github.com/SocialGouv/cdtn-admin/issues/1349)) ([a9c6ee9](https://github.com/SocialGouv/cdtn-admin/commit/a9c6ee9dc3c791f39e732f21ffd119026630128a))

# [2.40.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.39.7...v2.40.0) (2024-04-02)

### Features

- 1308 admin extraction des prqualifis ([#1315](https://github.com/SocialGouv/cdtn-admin/issues/1315)) ([cef0ceb](https://github.com/SocialGouv/cdtn-admin/commit/cef0cebe84919b58045bb369a5d49b72c211ea7f))
- **export:** ajout de contexte sur l'erreur quand on récupère les docs ([#1347](https://github.com/SocialGouv/cdtn-admin/issues/1347)) ([45a81c0](https://github.com/SocialGouv/cdtn-admin/commit/45a81c045d4147c3fab979ace03aa73e14398e04))

## [2.39.7](https://github.com/SocialGouv/cdtn-admin/compare/v2.39.6...v2.39.7) (2024-03-28)

### Bug Fixes

- **glossary:** gère le cas de multiple strong dans un summary ([#1343](https://github.com/SocialGouv/cdtn-admin/issues/1343)) ([022d313](https://github.com/SocialGouv/cdtn-admin/commit/022d313aa06b7f270de1e55deabb9529dab69681))
- reload latest timeline db data in dev ([#1337](https://github.com/SocialGouv/cdtn-admin/issues/1337)) ([934e526](https://github.com/SocialGouv/cdtn-admin/commit/934e5264cc668ca9830f999da5e9591b9105216b))

## [2.39.6](https://github.com/SocialGouv/cdtn-admin/compare/v2.39.5...v2.39.6) (2024-03-27)

### Features

- add lot 5 (linked) ([#1336](https://github.com/SocialGouv/cdtn-admin/issues/1336)) ([e6bcc00](https://github.com/SocialGouv/cdtn-admin/commit/e6bcc002fe89b124f01fcb13b90670dca9e1a94c))

## [2.39.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.39.4...v2.39.5) (2024-03-26)

### Bug Fixes

- up ([0185d77](https://github.com/SocialGouv/cdtn-admin/commit/0185d77a22dc80d5168abcc9705d409d95d97516))

## [2.39.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.39.3...v2.39.4) (2024-03-26)

### Bug Fixes

- add missing hasura dependency to pg ([3ebc0b7](https://github.com/SocialGouv/cdtn-admin/commit/3ebc0b718d59ea48b426e456ec66d3dcb022bcfb))
- recovery name ([6bca263](https://github.com/SocialGouv/cdtn-admin/commit/6bca2634b83aaf4474cd71b587cead06ef09f032))

## [2.39.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.39.2...v2.39.3) (2024-03-25)

### Bug Fixes

- sealedsecret spec ([1597b26](https://github.com/SocialGouv/cdtn-admin/commit/1597b26cb98bbf3add35793bf97392767ffd67e1))

## [2.39.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.39.1...v2.39.2) (2024-03-25)

### Bug Fixes

- ovh ([39ef3a8](https://github.com/SocialGouv/cdtn-admin/commit/39ef3a8d677a7e02de7fcbb6d493666944d20b49))
- ovh ([f272f45](https://github.com/SocialGouv/cdtn-admin/commit/f272f45b861a77ccefdeebe9ab91a181aed1a0a7))
- ovh preprod ([324ee96](https://github.com/SocialGouv/cdtn-admin/commit/324ee96a3d9a09602ba89ddb75cf98f27cd262fe))
- ovh preprod ([b57eec7](https://github.com/SocialGouv/cdtn-admin/commit/b57eec7a6883eb1e2ff567c1224d8305449fb26e))

## [2.39.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.39.0...v2.39.1) (2024-03-25)

### Bug Fixes

- backup incr ([5e12069](https://github.com/SocialGouv/cdtn-admin/commit/5e1206954804dc804130e0528a43b8475801a9ee))
- Revert fix: contribution description null ([#1303](https://github.com/SocialGouv/cdtn-admin/issues/1303)) ([#1328](https://github.com/SocialGouv/cdtn-admin/issues/1328)) ([21d8022](https://github.com/SocialGouv/cdtn-admin/commit/21d8022b791d1c46551af52a49efe910bfd74339))

# [2.39.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.38.0...v2.39.0) (2024-03-25)

### Bug Fixes

- contribution description null ([#1303](https://github.com/SocialGouv/cdtn-admin/issues/1303)) ([4df3e07](https://github.com/SocialGouv/cdtn-admin/commit/4df3e07b53c877f7f305fb19ed260d9626ee6dfb))
- **migration ovh:** mise à jour des urls en dev de serving ml ([#1324](https://github.com/SocialGouv/cdtn-admin/issues/1324)) ([b54d17c](https://github.com/SocialGouv/cdtn-admin/commit/b54d17c704f6c02ec0f09de13ee0a46d72d56cf6))

### Features

- **information:** optimisation du chargement des contenus `relatedDocuments` pendant l'export ([#1319](https://github.com/SocialGouv/cdtn-admin/issues/1319)) ([b367d24](https://github.com/SocialGouv/cdtn-admin/commit/b367d24b8a1b5ee90f10b415348c0ab2473208f9))

# [2.38.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.37.1...v2.38.0) (2024-03-18)

### Bug Fixes

- **glossary:** exclure les titres et sous-titres provenant des contribs ([#1316](https://github.com/SocialGouv/cdtn-admin/issues/1316)) ([8f3e62d](https://github.com/SocialGouv/cdtn-admin/commit/8f3e62d9b3e57e9d699552bcce583fca8eaecd47))

### Features

- **menu:** réorganisation du menu ([#1298](https://github.com/SocialGouv/cdtn-admin/issues/1298)) ([2cf535d](https://github.com/SocialGouv/cdtn-admin/commit/2cf535dd33e62cc9404741f6a7e8e15b246f2861))

## [2.37.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.37.0...v2.37.1) (2024-03-13)

### Bug Fixes

- **s3:** correction de la suppression des fichiers + ajout de logs ([#1318](https://github.com/SocialGouv/cdtn-admin/issues/1318)) ([1ba6137](https://github.com/SocialGouv/cdtn-admin/commit/1ba6137a45f7fab619c1fce220b358b77ae0d04b))

# [2.37.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.36.0...v2.37.0) (2024-03-13)

### Features

- **upload:** migration de l'upload `azure` vers `s3` ([#1309](https://github.com/SocialGouv/cdtn-admin/issues/1309)) ([c0c2a18](https://github.com/SocialGouv/cdtn-admin/commit/c0c2a18051978f3be859e1610658617296db3a28))

# [2.36.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.35.1...v2.36.0) (2024-03-08)

### Features

- Linked/1291 admin cas spécifique des cc non étendues message bloc ([#1302](https://github.com/SocialGouv/cdtn-admin/issues/1302)) ([5622cc2](https://github.com/SocialGouv/cdtn-admin/commit/5622cc2f18484c0711dafabe9019ab60db2f29f8))

## [2.35.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.35.0...v2.35.1) (2024-03-05)

### Features

- **contribution:** livraison du lot 4 ([#1311](https://github.com/SocialGouv/cdtn-admin/issues/1311)) ([0bd7f49](https://github.com/SocialGouv/cdtn-admin/commit/0bd7f49d3368d0c8b8aa53a315c1559378430750))

# [2.35.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.34.4...v2.35.0) (2024-03-04)

### Bug Fixes

- **export:** affichage du nombre de documents mis à jour ([#1295](https://github.com/SocialGouv/cdtn-admin/issues/1295)) ([684db49](https://github.com/SocialGouv/cdtn-admin/commit/684db49b2a6022e8747156ab60a06d14e1121988))
- **export:** améliorer un message d'erreur lors de l'export des contributions ([#1304](https://github.com/SocialGouv/cdtn-admin/issues/1304)) ([a066a9b](https://github.com/SocialGouv/cdtn-admin/commit/a066a9bce023e3b56dad718bcfd05f71bc38f566))
- **information:** supprimer le document associé au contenu ([#1307](https://github.com/SocialGouv/cdtn-admin/issues/1307)) ([4914239](https://github.com/SocialGouv/cdtn-admin/commit/49142399063e15d61f09cf8c5b32dc9fdc61ef37))
- **MEP:** ajout des nouvelles contribs dans les liste des documents affichés dans la popup quand on lance une MEP ([#1274](https://github.com/SocialGouv/cdtn-admin/issues/1274)) ([4693535](https://github.com/SocialGouv/cdtn-admin/commit/4693535ee5248c336cf197e05287d2b00256dc48))
- **refacto:** remove un-needed frontend component Inline ([#1299](https://github.com/SocialGouv/cdtn-admin/issues/1299)) ([cd6ed47](https://github.com/SocialGouv/cdtn-admin/commit/cd6ed4731fc864bc1feda59518041056ee7e7739))

### Features

- **agreements:** export des conventions collectives sur azure ([#1280](https://github.com/SocialGouv/cdtn-admin/issues/1280)) ([4a092d8](https://github.com/SocialGouv/cdtn-admin/commit/4a092d85513b0df83b057b384a44059cced4d793))
- **agreement:** supprimer une convention collective ([#1306](https://github.com/SocialGouv/cdtn-admin/issues/1306)) ([43e5981](https://github.com/SocialGouv/cdtn-admin/commit/43e59815501414d0f7218d34a64ed4aaeaf4e6b7))
- implementation message cc non etendue ([#1300](https://github.com/SocialGouv/cdtn-admin/issues/1300)) ([b419f18](https://github.com/SocialGouv/cdtn-admin/commit/b419f1865fefe3c1603675e938a46843622964ac)), closes [#1305](https://github.com/SocialGouv/cdtn-admin/issues/1305)
- **ingester:** garder la même url des fiches-sp et fiches-mt si le titre change ([#1294](https://github.com/SocialGouv/cdtn-admin/issues/1294)) ([040c9dd](https://github.com/SocialGouv/cdtn-admin/commit/040c9dda622b62e0b48fc31a9f7e87d99a8dc545))

## [2.34.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.34.3...v2.34.4) (2024-02-19)

### Bug Fixes

- **glossary:** rajout du `slug` et des `references` pour le glossaire ([#1297](https://github.com/SocialGouv/cdtn-admin/issues/1297)) ([43f81b9](https://github.com/SocialGouv/cdtn-admin/commit/43f81b967b4c7579d2b8e9ba99ce58172055b671))
- **references:** ouverture des liens sans le `_blank` ([#1296](https://github.com/SocialGouv/cdtn-admin/issues/1296)) ([3a07524](https://github.com/SocialGouv/cdtn-admin/commit/3a07524ccd6875bcb6d246460681c93298d884a7))

## [2.34.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.34.2...v2.34.3) (2024-02-19)

**Note:** Version bump only for package cdtn-admin

## [2.34.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.34.1...v2.34.2) (2024-02-16)

### Features

- **contributions:** activation du lot 3 ([#1288](https://github.com/SocialGouv/cdtn-admin/issues/1288)) ([82d0d36](https://github.com/SocialGouv/cdtn-admin/commit/82d0d3685f566ddbeb0e2c8bf64eb0b2e55ef619))

## [2.34.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.34.0...v2.34.1) (2024-02-14)

### Bug Fixes

- sealed export elasticsearch ([#1289](https://github.com/SocialGouv/cdtn-admin/issues/1289)) ([445a717](https://github.com/SocialGouv/cdtn-admin/commit/445a717089add972b22f3c6828d3a7b1f06f9495))

# [2.34.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.33.0...v2.34.0) (2024-02-14)

### Bug Fixes

- **contribution:** rendu des headings ([#1286](https://github.com/SocialGouv/cdtn-admin/issues/1286)) ([803fb0a](https://github.com/SocialGouv/cdtn-admin/commit/803fb0afc09b3ca72412f802ea0cadb52fec3c08))

### Features

- **agreement:** ajout d'une page pour gérer les conventions collectives ([#1269](https://github.com/SocialGouv/cdtn-admin/issues/1269)) ([7ee6b47](https://github.com/SocialGouv/cdtn-admin/commit/7ee6b477c77eabb87c97c2f8f87ff8cee4463227))
- **agreement:** ne pas récupérer les conventions collectives depuis kali-data ([#1275](https://github.com/SocialGouv/cdtn-admin/issues/1275)) ([ef66ba2](https://github.com/SocialGouv/cdtn-admin/commit/ef66ba23e75ff1e0d0efeca798fe13899e08ee89))
- **agreement:** publication d'une convention collective ([#1273](https://github.com/SocialGouv/cdtn-admin/issues/1273)) ([d1f402f](https://github.com/SocialGouv/cdtn-admin/commit/d1f402f52a655574eaf0268d765714c53b3560ff))
- **export:** ajout du nombre de documents à chaque export ([#1268](https://github.com/SocialGouv/cdtn-admin/issues/1268)) ([4500f96](https://github.com/SocialGouv/cdtn-admin/commit/4500f96668e4075ceedfe40df0480a08e65159e2))
- **export:** migration de fetch vers urql ([#1281](https://github.com/SocialGouv/cdtn-admin/issues/1281)) ([16a3e78](https://github.com/SocialGouv/cdtn-admin/commit/16a3e78e94f8ce7c6d16b22fc2425d45371b5396))
- **glossaire:** retrait du markdown dans les définitions du glossaire ([#1272](https://github.com/SocialGouv/cdtn-admin/issues/1272)) ([5e1aa89](https://github.com/SocialGouv/cdtn-admin/commit/5e1aa89e78873e1faa3af787d550cdb7f81c73b0))
- **references:** ajout d'une UI sur les pages `informations`, `contributions`, `modeles-de-courrier` qui liste les contributions qui les citent ([#1271](https://github.com/SocialGouv/cdtn-admin/issues/1271)) ([a4c7e3e](https://github.com/SocialGouv/cdtn-admin/commit/a4c7e3e97ad31e2e6577036d862ddab135eea833))
- **scripts:** script permettant de reset l'env de dev à partir du backup ([#1279](https://github.com/SocialGouv/cdtn-admin/issues/1279)) ([ac91465](https://github.com/SocialGouv/cdtn-admin/commit/ac91465356073a6e1440c0cc86819eb58d3e6f57))

# [2.33.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.32.1...v2.33.0) (2024-02-06)

### Bug Fixes

- **alert:** utiliser la date de modification pour détecter les changements ([#1261](https://github.com/SocialGouv/cdtn-admin/issues/1261)) ([3e9c869](https://github.com/SocialGouv/cdtn-admin/commit/3e9c869f4feba6a81c97c5388b8a85173e579521))
- **fiche-sp:** nouveau format de l'url pour les fiches pros ([#1265](https://github.com/SocialGouv/cdtn-admin/issues/1265)) ([03da701](https://github.com/SocialGouv/cdtn-admin/commit/03da7017354ad8edde07506a37eeffc9a9de7495))

### Features

- **contributions:** transformation des H3 et H4 des contributions en titre et sous-titres ([#1259](https://github.com/SocialGouv/cdtn-admin/issues/1259)) ([f1fdaa1](https://github.com/SocialGouv/cdtn-admin/commit/f1fdaa1f75923cae09517bc65bb716345275d3d7))

## [2.32.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.32.0...v2.32.1) (2024-01-26)

### Bug Fixes

- **contributions:** ajout des contributions pour les contributions sans CDT ([#1262](https://github.com/SocialGouv/cdtn-admin/issues/1262)) ([593812c](https://github.com/SocialGouv/cdtn-admin/commit/593812c22462ab35a597d47bd5c3dad6df7e3517))
- **contributions:** remove multiline from description field ([#1263](https://github.com/SocialGouv/cdtn-admin/issues/1263)) ([1ab70b5](https://github.com/SocialGouv/cdtn-admin/commit/1ab70b57f1a09e69a9d3daa9b804c9fe06c3b51e))
- **scripts:** ajout de la création automatique du folder ([#1260](https://github.com/SocialGouv/cdtn-admin/issues/1260)) ([97303bd](https://github.com/SocialGouv/cdtn-admin/commit/97303bd2263a68cec76ce17f337e61cbe46cd372))

# [2.32.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.31.1...v2.32.0) (2024-01-23)

### Bug Fixes

- **contribution:** générer une description pour les contenus qui n'ont pas de CDT ([#1249](https://github.com/SocialGouv/cdtn-admin/issues/1249)) ([d23a8e6](https://github.com/SocialGouv/cdtn-admin/commit/d23a8e6b8ff47471e209a2cb10af1b7172d53147))
- **ingester logs:** add logs during ingester to debug contributions export ([#1257](https://github.com/SocialGouv/cdtn-admin/issues/1257)) ([c2ab168](https://github.com/SocialGouv/cdtn-admin/commit/c2ab168d5a7d2c1e9c995e9f983badb6fbae25c6))

### Features

- **liste des réponses:** affichage du type de chaque réponse ([#1236](https://github.com/SocialGouv/cdtn-admin/issues/1236)) ([18d77f3](https://github.com/SocialGouv/cdtn-admin/commit/18d77f31ef3d8382c374577fe398e0f8db22fabf))

## [2.31.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.31.0...v2.31.1) (2024-01-19)

### Bug Fixes

- duplicate initial id 39 51 ([#1246](https://github.com/SocialGouv/cdtn-admin/issues/1246)) ([2f1cdc0](https://github.com/SocialGouv/cdtn-admin/commit/2f1cdc03ec35905a1825f9173f103e11f95f6d49))

# [2.31.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.30.3...v2.31.0) (2024-01-18)

### Bug Fixes

- **contributions:** desactive la logique sur les CCs qui ne prévoit rien qui renvoie vers le CDT qui prévoit rien ([#1230](https://github.com/SocialGouv/cdtn-admin/issues/1230)) ([85b4e72](https://github.com/SocialGouv/cdtn-admin/commit/85b4e72e91f28498fe3b29da81d6dd610294b71f))
- **glossaire:** ignore les headings dans le glossaire ([#1235](https://github.com/SocialGouv/cdtn-admin/issues/1235)) ([f0de3af](https://github.com/SocialGouv/cdtn-admin/commit/f0de3af92c845e71c476046f455c626fb70ef6ae))

### Features

- **contributions:** affichage de l'input `fiche-sp` et `generic_ne_prevoit_rien` que si les valeurs du switchs sont les bonnes ([#1228](https://github.com/SocialGouv/cdtn-admin/issues/1228)) ([4e6afeb](https://github.com/SocialGouv/cdtn-admin/commit/4e6afebc1b47d6a083dd0aae1937c81f58a4a953))

## [2.30.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.30.2...v2.30.3) (2024-01-11)

### Bug Fixes

- migration de la question 39 et 51 ([#1229](https://github.com/SocialGouv/cdtn-admin/issues/1229)) ([37cb48f](https://github.com/SocialGouv/cdtn-admin/commit/37cb48f8fa16d1cf0ac5ea06b014c2a214583440))

## [2.30.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.30.1...v2.30.2) (2024-01-10)

**Note:** Version bump only for package cdtn-admin

## [2.30.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.30.0...v2.30.1) (2024-01-10)

### Bug Fixes

- **k8s:** set the good backup key ([#1194](https://github.com/SocialGouv/cdtn-admin/issues/1194)) ([f60fab5](https://github.com/SocialGouv/cdtn-admin/commit/f60fab57ca4830693036893ba4f07af8d0dbb5c3))

# [2.30.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.29.1...v2.30.0) (2024-01-10)

### Bug Fixes

- **build:** set environment variable of fetch in int ([73e05ba](https://github.com/SocialGouv/cdtn-admin/commit/73e05ba0e1fefee133e537bf94b553c75f9436aa))
- contribution description vide ou mal ecrite ([#1217](https://github.com/SocialGouv/cdtn-admin/issues/1217)) ([b846754](https://github.com/SocialGouv/cdtn-admin/commit/b8467541e94983ed19c585f3646dc156eb8743b1))
- **contributions:** ajout des références sur les CCs référençant le CDT ([#1216](https://github.com/SocialGouv/cdtn-admin/issues/1216)) ([20ac4a2](https://github.com/SocialGouv/cdtn-admin/commit/20ac4a2207005b1fbe634d5f793fa4f041819919))
- **export:** modification des valeurs du fetch ([#1218](https://github.com/SocialGouv/cdtn-admin/issues/1218)) ([95b092a](https://github.com/SocialGouv/cdtn-admin/commit/95b092a1935a62af6466218535ae0e54db884d28))
- **wording:** renommage du champs "Message d'alerte pour les CC non traitées" ([#1222](https://github.com/SocialGouv/cdtn-admin/issues/1222)) ([3634cd6](https://github.com/SocialGouv/cdtn-admin/commit/3634cd6f743029d8e2eb1189afeae66351d7167e))

### Features

- afficher les themes avec moins d'éléments en priorité ([#1214](https://github.com/SocialGouv/cdtn-admin/issues/1214)) ([8c1884c](https://github.com/SocialGouv/cdtn-admin/commit/8c1884cf55921dede5297d57cefea6d202f03abe))
- **ccs:** activation des CCs du lot 2 pour les nouvelles contribs ([#1166](https://github.com/SocialGouv/cdtn-admin/issues/1166)) ([384e737](https://github.com/SocialGouv/cdtn-admin/commit/384e73746a253d01090cf10b55cf4d03cf06c1f0))
- **scripts:** support de DBeaver et ajout d'un script pour dump une BDD ([#1224](https://github.com/SocialGouv/cdtn-admin/issues/1224)) ([4c3f76b](https://github.com/SocialGouv/cdtn-admin/commit/4c3f76bcfb1789f7dce83b56270abec0f9dce8a1))

## [2.29.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.29.0...v2.29.1) (2023-12-28)

### Bug Fixes

- **alert-cli:** contenus éditoriaux qui peuvent être `undefined` si aucun n'élément est renseigné ([#1211](https://github.com/SocialGouv/cdtn-admin/issues/1211)) ([0c36c57](https://github.com/SocialGouv/cdtn-admin/commit/0c36c57eb9f815ea641be5ec8edf341716f5ae73))

# [2.29.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.28.4...v2.29.0) (2023-12-27)

### Bug Fixes

- algorithme de changement de position des thèmes ([#1204](https://github.com/SocialGouv/cdtn-admin/issues/1204)) ([8f1731b](https://github.com/SocialGouv/cdtn-admin/commit/8f1731bd9e8265e24f155939010b3c9c06e73432))
- **ci:** add test on ci for `@shared/utils` ([4e80943](https://github.com/SocialGouv/cdtn-admin/commit/4e809430518919dd8a81c237c646688d837197af))
- **informations:** desactivation de l'UI de création de page information sur `Contenu` ([#1208](https://github.com/SocialGouv/cdtn-admin/issues/1208)) ([3595ead](https://github.com/SocialGouv/cdtn-admin/commit/3595eadb075c073e2c0d0f195ba8f039c5b03d58))
- **ingester:** utilisation du flag active depuis kali_data ([#1200](https://github.com/SocialGouv/cdtn-admin/issues/1200)) ([aa428d7](https://github.com/SocialGouv/cdtn-admin/commit/aa428d7979ab9731ca7f86f6ac8dc4f716011b4f))

### Features

- **alert-cli:** ajout du support des fiche-sp au niveau des contributions ([#1205](https://github.com/SocialGouv/cdtn-admin/issues/1205)) ([add9832](https://github.com/SocialGouv/cdtn-admin/commit/add98324e06c3db9305b15c8d9c796ab8f94faa5))
- **contrib:** gestion des contrib sans CDT pour les génériques ([#1160](https://github.com/SocialGouv/cdtn-admin/issues/1160)) ([4e4dbaa](https://github.com/SocialGouv/cdtn-admin/commit/4e4dbaa3f90dc201da3f6bf9150b60c2e01147b0))
- **export:** ajout du code du `@shared/elastic-document-adapter` dans le code de l'`export-elasticsearch` ([#1183](https://github.com/SocialGouv/cdtn-admin/issues/1183)) ([f6919b4](https://github.com/SocialGouv/cdtn-admin/commit/f6919b427befcc3a298aec3ac4182b2d392b8e34))
- **meta:** désactivation des anciennes ccs de la métallurgie ([#1167](https://github.com/SocialGouv/cdtn-admin/issues/1167)) ([fff0b48](https://github.com/SocialGouv/cdtn-admin/commit/fff0b48e5c1e6a9f88a3b606dd5a72b3a0729675)), closes [#1157](https://github.com/SocialGouv/cdtn-admin/issues/1157) [#1197](https://github.com/SocialGouv/cdtn-admin/issues/1197)
- possibilité de publier des contributions même s'il y a des références vers des documents inexistants ([#1192](https://github.com/SocialGouv/cdtn-admin/issues/1192)) ([9971c83](https://github.com/SocialGouv/cdtn-admin/commit/9971c83d1f5d872d75595bfb524f6b02890e5856))

## [2.28.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.28.3...v2.28.4) (2023-12-21)

### Bug Fixes

- réduction de la taille du batch de l'export ([#1206](https://github.com/SocialGouv/cdtn-admin/issues/1206)) ([6e8d968](https://github.com/SocialGouv/cdtn-admin/commit/6e8d968972d0d2c085968cea1135da94abbe7f55))

## [2.28.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.28.2...v2.28.3) (2023-12-20)

### Bug Fixes

- **export:** ne pas remonter les thèmes vides sur les kali-block ([#1201](https://github.com/SocialGouv/cdtn-admin/issues/1201)) ([50496fd](https://github.com/SocialGouv/cdtn-admin/commit/50496fd7c3075f730c2f99b12249738c4659ae54))
- **publish:** les réponses spécifiques ne doivent pas être searchable ([#1203](https://github.com/SocialGouv/cdtn-admin/issues/1203)) ([fbdb7d0](https://github.com/SocialGouv/cdtn-admin/commit/fbdb7d0a43e7b6e896c903e432a8f6a134c1c9fe))
- **ui:** possibilité de lancer export (pour utiliser le feature de timeout de l'API) ([#1193](https://github.com/SocialGouv/cdtn-admin/issues/1193)) ([24cf061](https://github.com/SocialGouv/cdtn-admin/commit/24cf061cdb43da56ba3b85571a41b8d8d4781286))

### Features

- ajout d'un script pour faciliter la connexion à la DB sur kube ([#1190](https://github.com/SocialGouv/cdtn-admin/issues/1190)) ([2986e12](https://github.com/SocialGouv/cdtn-admin/commit/2986e1262d15acc3b0d1da0d33d2beb663ae204f))

## [2.28.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.28.1...v2.28.2) (2023-12-19)

### Bug Fixes

- **contribution:** corrige les unique_id en double dans la table documents ([#1191](https://github.com/SocialGouv/cdtn-admin/issues/1191)) ([91fd2b0](https://github.com/SocialGouv/cdtn-admin/commit/91fd2b03843ca8cdc78a5514a6be0e40d57897c0))

## [2.28.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.28.0...v2.28.1) (2023-12-18)

### Bug Fixes

- **contribution:** autoriser les alertes dans les accordéons ([#1189](https://github.com/SocialGouv/cdtn-admin/issues/1189)) ([752b23e](https://github.com/SocialGouv/cdtn-admin/commit/752b23e0ceda0103f66f3e29a76ceb8c8f744237))
- **port:** set default port at 3001 in local ([7734527](https://github.com/SocialGouv/cdtn-admin/commit/773452793836c9bdcd92fda96584f528aee26860))

# [2.28.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.27.2...v2.28.0) (2023-12-18)

### Bug Fixes

- **ci:** remove cronjob from dev deployment ([194e6ea](https://github.com/SocialGouv/cdtn-admin/commit/194e6eaf1bb4876d64ca2972a7e00d2ef2f45b0a))
- **contribution:** autoriser un message block vide ([#1165](https://github.com/SocialGouv/cdtn-admin/issues/1165)) ([aedddc4](https://github.com/SocialGouv/cdtn-admin/commit/aedddc4e6dd4672661d095ed8464591f2dfbb195))
- **contribution:** changement de l'index de la question 54 à 55 ([#1174](https://github.com/SocialGouv/cdtn-admin/issues/1174)) ([c9f52a9](https://github.com/SocialGouv/cdtn-admin/commit/c9f52a9fd095a57d00fdeff299b8a05795f0b620))
- **contribution:** récupération des thèmes depuis les anciennes contributions ([#1163](https://github.com/SocialGouv/cdtn-admin/issues/1163)) ([7e0efcd](https://github.com/SocialGouv/cdtn-admin/commit/7e0efcdc925c28a2e6fe0a957279f05ceb8d8a96))
- **documentation:** changement au niveau du déploiement des branches frontend / backend ([#1164](https://github.com/SocialGouv/cdtn-admin/issues/1164)) ([040e2e3](https://github.com/SocialGouv/cdtn-admin/commit/040e2e383d0334a412c116fb8738552b9d4b1e96))
- **export:** ajout des messages d'erreur au niveau de l'UI de l'export ([#1171](https://github.com/SocialGouv/cdtn-admin/issues/1171)) ([2375126](https://github.com/SocialGouv/cdtn-admin/commit/237512634f8f6bc7d811db51fd3feb4521476334))
- **is_searchable:** mettre les documents searchable par défaut à la création ([#1181](https://github.com/SocialGouv/cdtn-admin/issues/1181)) ([ba7dc37](https://github.com/SocialGouv/cdtn-admin/commit/ba7dc3755c42dfe6f900b1fb96d47b6f6fbc190e))
- **themes:** add url for external link ([#1180](https://github.com/SocialGouv/cdtn-admin/issues/1180)) ([720219d](https://github.com/SocialGouv/cdtn-admin/commit/720219d3bc5c03b66fa7c3dce27d27429a8f14bf))

### Features

- changement de wording pour le bloc2 ([#1177](https://github.com/SocialGouv/cdtn-admin/issues/1177)) ([94d2b9a](https://github.com/SocialGouv/cdtn-admin/commit/94d2b9ab17c8b9fc04d76a178d6566bb8960b89b))
- changement wording Les informations présentes sur cette page -> Ces informations ([#1170](https://github.com/SocialGouv/cdtn-admin/issues/1170)) ([7c7afae](https://github.com/SocialGouv/cdtn-admin/commit/7c7afae804c8e3f58ec47783f3795e5365b346b1))
- **contribution:** ajout du highlight sur la convention collective 3248 ([#1159](https://github.com/SocialGouv/cdtn-admin/issues/1159)) ([977a3b7](https://github.com/SocialGouv/cdtn-admin/commit/977a3b76b431770db852eb5f013de536d7eb4b11))
- **convention-collective:** support des contributions au nouveau format dans les pages CCs ([#1134](https://github.com/SocialGouv/cdtn-admin/issues/1134)) ([29b29cc](https://github.com/SocialGouv/cdtn-admin/commit/29b29cc1a7726e891681c65ed72830bb1a45d175)), closes [#1113](https://github.com/SocialGouv/cdtn-admin/issues/1113) [#1161](https://github.com/SocialGouv/cdtn-admin/issues/1161)
- **frontend:** utilisation du port 3001 ([#1173](https://github.com/SocialGouv/cdtn-admin/issues/1173)) ([651879c](https://github.com/SocialGouv/cdtn-admin/commit/651879cc3e2f2ba5d61cc55f7985ac1c1d76855c))
- improve publish multiple within question ([#1156](https://github.com/SocialGouv/cdtn-admin/issues/1156)) ([b42640d](https://github.com/SocialGouv/cdtn-admin/commit/b42640dcf34659795398a7aaf57c4624fc0385dc))
- **ingester:** ajout du highlight sur les pages qui n'ont pas d'`id` ([#1172](https://github.com/SocialGouv/cdtn-admin/issues/1172)) ([d72490f](https://github.com/SocialGouv/cdtn-admin/commit/d72490fe86f2474ef9b78fe959e5254d7ed5f291))
- retirer CC 650 des contributions ([#1145](https://github.com/SocialGouv/cdtn-admin/issues/1145)) ([9edbb8a](https://github.com/SocialGouv/cdtn-admin/commit/9edbb8a2a5a0476e1e9e6b41df1826284b21d3f9))

### Reverts

- Revert "fix(documentation): changement au niveau du déploiement des branches frontend / backend" (#1175) ([c04b1ea](https://github.com/SocialGouv/cdtn-admin/commit/c04b1ea30f7e2879d25d74655507992300fdee59)), closes [#1175](https://github.com/SocialGouv/cdtn-admin/issues/1175) [#1164](https://github.com/SocialGouv/cdtn-admin/issues/1164)

## [2.27.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.27.1...v2.27.2) (2023-12-08)

### Bug Fixes

- **admin:** ES prod index ([15eca1f](https://github.com/SocialGouv/cdtn-admin/commit/15eca1fe25adc75f28000f8809b674a68b95b13a))

## [2.27.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.27.0...v2.27.1) (2023-12-08)

### Bug Fixes

- **ingester:** set pmap instead of promise.all ([248870c](https://github.com/SocialGouv/cdtn-admin/commit/248870c8761f7707f17a354f87646e5a866daa0b))

# [2.27.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.26.2...v2.27.0) (2023-12-07)

### Bug Fixes

- add job preprod ([#1152](https://github.com/SocialGouv/cdtn-admin/issues/1152)) ([a9fc6fd](https://github.com/SocialGouv/cdtn-admin/commit/a9fc6fdeec2daf81e0acbe9dbee97513a7311182))
- utiliser une version 4.0.0 de p-map ([#1149](https://github.com/SocialGouv/cdtn-admin/issues/1149)) ([7c96256](https://github.com/SocialGouv/cdtn-admin/commit/7c9625600fb26419a763d1404577659a18bb53d3))

### Features

- **alert-cli:** ajout des nouvelles contributions + correction pour les anciennes contributions ([#1150](https://github.com/SocialGouv/cdtn-admin/issues/1150)) ([8379d6d](https://github.com/SocialGouv/cdtn-admin/commit/8379d6d57b89863768635790b66632841be255ca))

## [2.26.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.26.1...v2.26.2) (2023-12-05)

### Bug Fixes

- limite la concurrency lors de la récupération des contenus liés ([#1148](https://github.com/SocialGouv/cdtn-admin/issues/1148)) ([74874b1](https://github.com/SocialGouv/cdtn-admin/commit/74874b1bf4356a8d5ee2f468cd55da4470ee320c))

## [2.26.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.26.0...v2.26.1) (2023-12-05)

### Bug Fixes

- ne pas afficher les contributions personnalisées dans les non thémés ([#1146](https://github.com/SocialGouv/cdtn-admin/issues/1146)) ([be664a7](https://github.com/SocialGouv/cdtn-admin/commit/be664a781144c6528d12501d590dfac1b940cd3d))
- ne pas récupérer les contenus liés dépubliés ([#1147](https://github.com/SocialGouv/cdtn-admin/issues/1147)) ([2fa0af5](https://github.com/SocialGouv/cdtn-admin/commit/2fa0af52c269791c684ca232e67526193fdaa169))

# [2.26.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.25.1...v2.26.0) (2023-12-04)

### Bug Fixes

- **contributions:** augmentation de la taille des titres des accordéons ([#1130](https://github.com/SocialGouv/cdtn-admin/issues/1130)) ([8448f9e](https://github.com/SocialGouv/cdtn-admin/commit/8448f9ee2cf2adc1c202c97c4405a35677a6f778))
- **popup maj:** suppression du "0" sur la popup qui liste les documents avant une MAJ preprod/prod ([#1135](https://github.com/SocialGouv/cdtn-admin/issues/1135)) ([80b0fa4](https://github.com/SocialGouv/cdtn-admin/commit/80b0fa4fa67f28823f72a70f4246b68a3d3ce1e7))

### Features

- 1136 faire un script pour retirer les h5 et h6 des réponses ([#1138](https://github.com/SocialGouv/cdtn-admin/issues/1138)) ([6a6ebb9](https://github.com/SocialGouv/cdtn-admin/commit/6a6ebb92e0880419e886ef586959e55d67a32ae6))
- add form tests ([#1089](https://github.com/SocialGouv/cdtn-admin/issues/1089)) ([b0aa4b5](https://github.com/SocialGouv/cdtn-admin/commit/b0aa4b56d79c6b3891c94526b00832963782632f))
- autoriser l'ajout de h4 dans les accordéons + interdire ajout h3 ([#1140](https://github.com/SocialGouv/cdtn-admin/issues/1140)) ([65d5c8a](https://github.com/SocialGouv/cdtn-admin/commit/65d5c8a37bc270bb069a30b8f3a4f3e0617cdeba))
- **contributions:** ajout des contributions à l'api publish ([#1110](https://github.com/SocialGouv/cdtn-admin/issues/1110)) ([2ed595c](https://github.com/SocialGouv/cdtn-admin/commit/2ed595cf98720e960dc7d74f28da1a8c3a1b3bd4)), closes [#1113](https://github.com/SocialGouv/cdtn-admin/issues/1113)

## [2.25.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.25.0...v2.25.1) (2023-11-29)

### Features

- ajout du champs hightlight a la table document ([#1118](https://github.com/SocialGouv/cdtn-admin/issues/1118)) ([2bd4045](https://github.com/SocialGouv/cdtn-admin/commit/2bd404515bbc72b986f79b4b088bc0064d3afedb))

# [2.25.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.24.2...v2.25.0) (2023-11-24)

### Bug Fixes

- update replicas for export ([#1131](https://github.com/SocialGouv/cdtn-admin/issues/1131)) ([615cc15](https://github.com/SocialGouv/cdtn-admin/commit/615cc152c40c2a8bd78ca6082bfc793c23666262))

### Features

- ajout des textes pour message blocs ([#1121](https://github.com/SocialGouv/cdtn-admin/issues/1121)) ([8d81ae8](https://github.com/SocialGouv/cdtn-admin/commit/8d81ae8083558905db7b3a5dbdc4f56cd505f0c6))

## [2.24.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.24.1...v2.24.2) (2023-11-20)

### Bug Fixes

- **alert:** scrap MT qui est à jour par rapport à CDTN ([#1127](https://github.com/SocialGouv/cdtn-admin/issues/1127)) ([e9fa5a9](https://github.com/SocialGouv/cdtn-admin/commit/e9fa5a9075a4eb0b4ef07d842fa271df62fc2c4b))

## [2.24.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.24.0...v2.24.1) (2023-11-20)

### Bug Fixes

- **contributions:** correction des liens vers les conventions collectives ([#1126](https://github.com/SocialGouv/cdtn-admin/issues/1126)) ([7ad182f](https://github.com/SocialGouv/cdtn-admin/commit/7ad182fe434d76950e5a697490c0acfca15863e6))

# [2.24.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.23.0...v2.24.0) (2023-11-15)

### Features

- ajout du h4 pour l'éditeur ([#1115](https://github.com/SocialGouv/cdtn-admin/issues/1115)) ([aba9242](https://github.com/SocialGouv/cdtn-admin/commit/aba92420e369bcd46d37eea38b825d365ac9963c))

# [2.23.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.22.0...v2.23.0) (2023-11-10)

### Bug Fixes

- inject highlights on contributions ([#1107](https://github.com/SocialGouv/cdtn-admin/issues/1107)) ([ca7d70a](https://github.com/SocialGouv/cdtn-admin/commit/ca7d70a5f6d4159d182d64a2f14691733a998ae0))

### Features

- ajout de la gestion des modèles de document ([#1031](https://github.com/SocialGouv/cdtn-admin/issues/1031)) ([97b25d0](https://github.com/SocialGouv/cdtn-admin/commit/97b25d025ea874b00639be505f8a61517cafbd92))

# [2.22.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.21.0...v2.22.0) (2023-11-08)

### Bug Fixes

- ajout du slugify sur les sections name ([#1099](https://github.com/SocialGouv/cdtn-admin/issues/1099)) ([1c4bab2](https://github.com/SocialGouv/cdtn-admin/commit/1c4bab2bfd53723e031585f23689441a343c7504))

### Features

- ajout des triggers sur la partie contribution ([#1069](https://github.com/SocialGouv/cdtn-admin/issues/1069)) ([3c627aa](https://github.com/SocialGouv/cdtn-admin/commit/3c627aa686f050a04f6463088356e61d8d1b1457))
- **editor:** optimisation de l'éditor de json + upgrade next 14 ([#1102](https://github.com/SocialGouv/cdtn-admin/issues/1102)) ([4ffdee5](https://github.com/SocialGouv/cdtn-admin/commit/4ffdee5cba4d8f91bdc21ce0bc1e7d3cd5783f8d))
- **ingester:** ne pas ingérer les conventions collectives qui ne sont pas actives ([#1105](https://github.com/SocialGouv/cdtn-admin/issues/1105)) ([e810721](https://github.com/SocialGouv/cdtn-admin/commit/e8107215175cf34680934849e760ea01ffd44adc))

# [2.21.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.20.1...v2.21.0) (2023-10-27)

### Bug Fixes

- **url:** remove www before FRONTEND_HOST variable ([d554b35](https://github.com/SocialGouv/cdtn-admin/commit/d554b35a00584d8532b0b3873d323600690f1f88))

### Features

- ajout de la 3248 ([#1094](https://github.com/SocialGouv/cdtn-admin/issues/1094)) ([fbef741](https://github.com/SocialGouv/cdtn-admin/commit/fbef7419a50216cae16e62cc5f0b0b5d53b81b5f))
- **export:** lister les documents déployés lors des mises à jours de prod et pre-prod ([#1064](https://github.com/SocialGouv/cdtn-admin/issues/1064)) ([6f4b263](https://github.com/SocialGouv/cdtn-admin/commit/6f4b263b86a2f9198b7da3e30e2da2c55ac8260b)), closes [#1040](https://github.com/SocialGouv/cdtn-admin/issues/1040)

## [2.20.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.20.0...v2.20.1) (2023-10-23)

### Bug Fixes

- **auth:** correction du bug qui fait que le contenu du json qui ne s'affiche pas + authentification à chaque refresh ([#1065](https://github.com/SocialGouv/cdtn-admin/issues/1065)) ([86f146e](https://github.com/SocialGouv/cdtn-admin/commit/86f146ef669adbc5447529bc8fb13dbb3acff9e5))

# [2.20.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.19.1...v2.20.0) (2023-10-19)

### Bug Fixes

- **alert-cli:** mise à jour des identifiants PISTE ([#1084](https://github.com/SocialGouv/cdtn-admin/issues/1084)) ([733b372](https://github.com/SocialGouv/cdtn-admin/commit/733b372526991fcc3bf63f4de4549eda88b1ddc8))
- **comments ui:** meilleur affiche des commentaires & changement de statuts dans les contribs ([#1070](https://github.com/SocialGouv/cdtn-admin/issues/1070)) ([59e35bb](https://github.com/SocialGouv/cdtn-admin/commit/59e35bbe0cc01d0b93d1d8a9bd54dd70f06b141f))
- **frontend:** ajout du titre dans le header ([#1085](https://github.com/SocialGouv/cdtn-admin/issues/1085)) ([8cdb494](https://github.com/SocialGouv/cdtn-admin/commit/8cdb494a9d094f37a0011550b8e2d483d6e2b03b))

### Features

- **admin:** ajout de la suppression d'un commentaire ([#1081](https://github.com/SocialGouv/cdtn-admin/issues/1081)) ([9503f87](https://github.com/SocialGouv/cdtn-admin/commit/9503f878ee7c384aed540bf4edf52767409e193f))
- afficher les erreurs dans un snackbar ([#1044](https://github.com/SocialGouv/cdtn-admin/issues/1044)) ([61accc3](https://github.com/SocialGouv/cdtn-admin/commit/61accc368fcb32363468e26a82359177d415419e))
- ajout des liens dans l editeur ([#1082](https://github.com/SocialGouv/cdtn-admin/issues/1082)) ([000828e](https://github.com/SocialGouv/cdtn-admin/commit/000828ed7b35248441c48efb1b18b1ea320d7295))
- **contrib:** désactivation du formulaire quand on soumet ([#1083](https://github.com/SocialGouv/cdtn-admin/issues/1083)) ([7bbdb95](https://github.com/SocialGouv/cdtn-admin/commit/7bbdb95204bb3286dd86bd4cc6b05e034c891883))
- popup confirmation avant quit ([#1077](https://github.com/SocialGouv/cdtn-admin/issues/1077)) ([4d574e4](https://github.com/SocialGouv/cdtn-admin/commit/4d574e4bb45e72deab890bc4c2190013e6fa8273))

## [2.19.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.19.0...v2.19.1) (2023-10-10)

### Bug Fixes

- bug contribution validation sur page non editable ([#1075](https://github.com/SocialGouv/cdtn-admin/issues/1075)) ([b63771a](https://github.com/SocialGouv/cdtn-admin/commit/b63771aab8f474aebee9eee4e5a8ef9e747ba01f))

# [2.19.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.18.0...v2.19.0) (2023-10-09)

### Bug Fixes

- **contributions:** restauration de la question 3 et suppression de la 5 ([#1068](https://github.com/SocialGouv/cdtn-admin/issues/1068)) ([f3bdf50](https://github.com/SocialGouv/cdtn-admin/commit/f3bdf50aa0d2a1ac305fdda20a5512add4dcddf3))
- **nextjs:** downgrade nextjs version ([#1071](https://github.com/SocialGouv/cdtn-admin/issues/1071)) ([bca21f8](https://github.com/SocialGouv/cdtn-admin/commit/bca21f80d9328e6f008dafa50ec71fd95b3c3b9f))

### Features

- **upload:** refacto files in typescript ([#1050](https://github.com/SocialGouv/cdtn-admin/issues/1050)) ([a70fc4f](https://github.com/SocialGouv/cdtn-admin/commit/a70fc4fdbf254876d80b0fc477062ce0983f58af))

# [2.18.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.17.9...v2.18.0) (2023-10-09)

### Bug Fixes

- contribution ref link ([#1047](https://github.com/SocialGouv/cdtn-admin/issues/1047)) ([1b44bfa](https://github.com/SocialGouv/cdtn-admin/commit/1b44bfa86f19da97d64e61db993c4013de268648))
- **dependencies:** remove un-used dependencies ([#1034](https://github.com/SocialGouv/cdtn-admin/issues/1034)) ([529ffb4](https://github.com/SocialGouv/cdtn-admin/commit/529ffb40bcf79738494d745b0bb756ebd43ab3a4))
- **wording:** rename answer type on contribution page ([#1052](https://github.com/SocialGouv/cdtn-admin/issues/1052)) ([2a0ace5](https://github.com/SocialGouv/cdtn-admin/commit/2a0ace55918f3bda72a34ae9ce8b81b92fdd5a16))

### Features

- 1032 admin amélioration bouton maj des données notamment le vraiment ([#1033](https://github.com/SocialGouv/cdtn-admin/issues/1033)) ([ee41911](https://github.com/SocialGouv/cdtn-admin/commit/ee419116d67ba45b11f32346ee323ae001c3a444))
- contribution zod ([#1056](https://github.com/SocialGouv/cdtn-admin/issues/1056)) ([6f8021f](https://github.com/SocialGouv/cdtn-admin/commit/6f8021fe83ce6969fa78e66e0e766595eaaf4159)), closes [#1040](https://github.com/SocialGouv/cdtn-admin/issues/1040)

### Reverts

- Revert "feat:1007 admin liste des contenus modifiés lors dune maj des données - page info (#1013)" ([ec3584f](https://github.com/SocialGouv/cdtn-admin/commit/ec3584f59094dc238d4ece3eeadd9c02993608af)), closes [#1013](https://github.com/SocialGouv/cdtn-admin/issues/1013)

## [2.17.9](https://github.com/SocialGouv/cdtn-admin/compare/v2.17.8...v2.17.9) (2023-09-29)

### Bug Fixes

- **dev:** correction du probleme de socket en phase de dev en HMR + suppression de sentry ([#1045](https://github.com/SocialGouv/cdtn-admin/issues/1045)) ([d371ec1](https://github.com/SocialGouv/cdtn-admin/commit/d371ec1e7e15b3bd4a017f021099ca0edc9c7911))

## [2.17.8](https://github.com/SocialGouv/cdtn-admin/compare/v2.17.7...v2.17.8) (2023-09-28)

### Bug Fixes

- **env:** set default credentials when `.env` is not set ([#1041](https://github.com/SocialGouv/cdtn-admin/issues/1041)) ([f545433](https://github.com/SocialGouv/cdtn-admin/commit/f54543347a4ed7ece6738b14ac42cbd9d6f828cc))
- **env:** use config file instead of env for public variable ([#1039](https://github.com/SocialGouv/cdtn-admin/issues/1039)) ([68eaefa](https://github.com/SocialGouv/cdtn-admin/commit/68eaefa0690e43699eca633d46ff1eda2ebb6058))
- **export:** add missing cdtn-elasticsearch to Dockerfile ([#1038](https://github.com/SocialGouv/cdtn-admin/issues/1038)) ([390e646](https://github.com/SocialGouv/cdtn-admin/commit/390e64660fcb8a7143970a20928e98d6da05c22f))

## [2.17.7](https://github.com/SocialGouv/cdtn-admin/compare/v2.17.6...v2.17.7) (2023-09-27)

### Bug Fixes

- **env:** remove env file in dockerfile ([34ab0ab](https://github.com/SocialGouv/cdtn-admin/commit/34ab0aba5a4dbc1eb9c1042eba7fd1dc8ee217e6))

## [2.17.6](https://github.com/SocialGouv/cdtn-admin/compare/v2.17.5...v2.17.6) (2023-09-27)

### Bug Fixes

- **env:** add env in gitignore ([d99d7c9](https://github.com/SocialGouv/cdtn-admin/commit/d99d7c9b221e3b48b1b897d9cbac515360edfed4))
- **env:** remove env in targets ([2262e45](https://github.com/SocialGouv/cdtn-admin/commit/2262e4515c01224af115f72b74eedcceca871f9e))

## [2.17.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.17.4...v2.17.5) (2023-09-27)

### Bug Fixes

- **actions:** use npm token explicit ([a1cb293](https://github.com/SocialGouv/cdtn-admin/commit/a1cb2939fa92fec92363c9d847b0d6365f3853bf))

## [2.17.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.17.3...v2.17.4) (2023-09-27)

### Bug Fixes

- **package.json:** set document-adapter to private ([a49917d](https://github.com/SocialGouv/cdtn-admin/commit/a49917d795263d8fe374ac69c628c78fe89b8166))

## [2.17.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.17.2...v2.17.3) (2023-09-27)

### Bug Fixes

- **contributions:** ajout d'un selecteur de references pour les fiches SP ([#1029](https://github.com/SocialGouv/cdtn-admin/issues/1029)) ([c57d763](https://github.com/SocialGouv/cdtn-admin/commit/c57d763762567d4d7497059a47e8b7b853e998df))
- **contributions:** rename otherAnswer field by contentType ([#1027](https://github.com/SocialGouv/cdtn-admin/issues/1027)) ([a590140](https://github.com/SocialGouv/cdtn-admin/commit/a5901403d289602c24f7b87c6b96ebeb2af39486))
- **contribution:** utilisation de l'ID de l'article à la place du CID pour générer le lien ([#1030](https://github.com/SocialGouv/cdtn-admin/issues/1030)) ([69f703c](https://github.com/SocialGouv/cdtn-admin/commit/69f703cb68bee64297ac678502d1f0368ed34d66))
- yarn berry + fetch + docker opti + sec ([#1012](https://github.com/SocialGouv/cdtn-admin/issues/1012)) ([81bce48](https://github.com/SocialGouv/cdtn-admin/commit/81bce4838781e60c05a084769a35cf0d2a26609c))

## [2.17.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.17.1...v2.17.2) (2023-09-25)

### Bug Fixes

- **kali ref:** fix kali ref on contributions ([#1026](https://github.com/SocialGouv/cdtn-admin/issues/1026)) ([19d20c0](https://github.com/SocialGouv/cdtn-admin/commit/19d20c0eda5167fb37524bf7bf9cba004b500e3c))

## [2.17.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.17.0...v2.17.1) (2023-09-25)

### Bug Fixes

- update npm sealed secret ([ba35f26](https://github.com/SocialGouv/cdtn-admin/commit/ba35f2659fa85334e8ca3dc48da8dcebd45cd3e6))

# [2.17.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.16.1...v2.17.0) (2023-09-25)

### Features

- ajout du support de l'accordéon sur les contributions ([#1020](https://github.com/SocialGouv/cdtn-admin/issues/1020)) ([c55bd4c](https://github.com/SocialGouv/cdtn-admin/commit/c55bd4cb09946c266a7e01775ef17e9884240270))
- **alerts:** ajout d'un feature de notification pour les alertes de la dares ([#1004](https://github.com/SocialGouv/cdtn-admin/issues/1004)) ([530043d](https://github.com/SocialGouv/cdtn-admin/commit/530043d68ce7def89555ae696d0ac2d6f9aa346b))
- remise des icones de status et ajout de l'index de question ([#1021](https://github.com/SocialGouv/cdtn-admin/issues/1021)) ([d734c39](https://github.com/SocialGouv/cdtn-admin/commit/d734c398d91e3bd6cd7348aeb706aa3c2a57bb8f)), closes [#1022](https://github.com/SocialGouv/cdtn-admin/issues/1022)

## [2.16.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.16.0...v2.16.1) (2023-09-20)

### Bug Fixes

- admin search content ([#1019](https://github.com/SocialGouv/cdtn-admin/issues/1019)) ([f1e3b18](https://github.com/SocialGouv/cdtn-admin/commit/f1e3b18776e39a3d84e00c58883a35ed403f852e))

# [2.16.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.15.1...v2.16.0) (2023-09-18)

### Features

- **contribs:** add global stats on contrib page ([#1017](https://github.com/SocialGouv/cdtn-admin/issues/1017)) ([a522361](https://github.com/SocialGouv/cdtn-admin/commit/a522361b83b6dc0f31914289b78ac62336db7cfd))
- mise à jour de l'heure du lancement de l'ingester ([#1018](https://github.com/SocialGouv/cdtn-admin/issues/1018)) ([6f41d65](https://github.com/SocialGouv/cdtn-admin/commit/6f41d6576b0b4175d32572343401d7ef35cbfd01))

## [2.15.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.15.0...v2.15.1) (2023-09-18)

### Bug Fixes

- correction sur le bouton de soumission au changement de mot de passe ([#1016](https://github.com/SocialGouv/cdtn-admin/issues/1016)) ([54269cc](https://github.com/SocialGouv/cdtn-admin/commit/54269ccc9cc2f1ce6388824ea18b0c22fba239df))

# [2.15.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.14.0...v2.15.0) (2023-09-15)

### Bug Fixes

- ne plus envoyer le secret_token depuis le frontend ([#1014](https://github.com/SocialGouv/cdtn-admin/issues/1014)) ([ff10f07](https://github.com/SocialGouv/cdtn-admin/commit/ff10f070ec6b45ab4f4aabd070afeb7917c524ca))

### Features

- gestion des conventions collectives sans page legifrance ([#1015](https://github.com/SocialGouv/cdtn-admin/issues/1015)) ([664bb5c](https://github.com/SocialGouv/cdtn-admin/commit/664bb5c0ef7a87a13cceb51b8086ace5bc74b88f))

# [2.14.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.13.0...v2.14.0) (2023-09-05)

### Bug Fixes

- add filtered for cc which doesnt have id in `kali-data` ([#1011](https://github.com/SocialGouv/cdtn-admin/issues/1011)) ([2bd15d8](https://github.com/SocialGouv/cdtn-admin/commit/2bd15d807a7b72ddca49751e023fed9b43a0e4e1))

### Features

- ajout des colonnes pour messages CC non géré/planifier ([#1005](https://github.com/SocialGouv/cdtn-admin/issues/1005)) ([5a68769](https://github.com/SocialGouv/cdtn-admin/commit/5a68769e55d4fcc0440f872cc68212ca4a63448e))
- ajout des tableaux dans l'editeur ([#1001](https://github.com/SocialGouv/cdtn-admin/issues/1001)) ([5866be8](https://github.com/SocialGouv/cdtn-admin/commit/5866be834d5f451ce52d6f25c6444b899e568447))
- migration to zod ([#1002](https://github.com/SocialGouv/cdtn-admin/issues/1002)) ([083c018](https://github.com/SocialGouv/cdtn-admin/commit/083c018388a5e6f9aa7a6c57587491a0c661bb33))

# [2.13.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.12.1...v2.13.0) (2023-08-25)

### Bug Fixes

- **build:** set utils in lib folder ([c9d29ac](https://github.com/SocialGouv/cdtn-admin/commit/c9d29acb0cb6c38e938016e2007c22bbf06d643d))
- **ci:** remove auto cronjob from preprod ([aef0d15](https://github.com/SocialGouv/cdtn-admin/commit/aef0d15d25fcdde0b2badfbdb52d98a01b1b88ca))
- **user:** be able to create a super user ([#991](https://github.com/SocialGouv/cdtn-admin/issues/991)) ([a000814](https://github.com/SocialGouv/cdtn-admin/commit/a000814fb63e4b0fcca8559907790b7c5ce1d36c))

### Features

- add warnings when DILA API call failed to get references ([#987](https://github.com/SocialGouv/cdtn-admin/issues/987)) ([65b922d](https://github.com/SocialGouv/cdtn-admin/commit/65b922d9cb6450a7a0246d628b30e0f93fbbf9ff))
- ameliorer le poid sur les contributions generique ([#997](https://github.com/SocialGouv/cdtn-admin/issues/997)) ([7a4c014](https://github.com/SocialGouv/cdtn-admin/commit/7a4c01427974af044bdac73919ee8ac83c3bb904))
- **ui:** replace `theme-ui` by `mui` + migration vers `dsfr` ([#992](https://github.com/SocialGouv/cdtn-admin/issues/992)) ([5241a6b](https://github.com/SocialGouv/cdtn-admin/commit/5241a6b7c16ea3df812fb8c39df9f4cb618391ca))

## [2.12.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.12.0...v2.12.1) (2023-08-04)

### Bug Fixes

- **theme-ui:** move component to mui on EditorialContent ([#970](https://github.com/SocialGouv/cdtn-admin/issues/970)) ([6d594df](https://github.com/SocialGouv/cdtn-admin/commit/6d594df92753ced786192c0fa74b25e6cff4e3f2))

# [2.12.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.11.4...v2.12.0) (2023-08-02)

### Bug Fixes

- **ingester:** retrait de la contrainte unique sur le CID d'un article ([#985](https://github.com/SocialGouv/cdtn-admin/issues/985)) ([d907b1a](https://github.com/SocialGouv/cdtn-admin/commit/d907b1a9e9aead78096054fe9c283ea3960918c5))

### Features

- use local diff when github API call fail ([#984](https://github.com/SocialGouv/cdtn-admin/issues/984)) ([2f0e37d](https://github.com/SocialGouv/cdtn-admin/commit/2f0e37de91dc0fa59067f7267ca10f2963528066))

## [2.11.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.11.3...v2.11.4) (2023-07-31)

### Bug Fixes

- on new file, patch return old file with value /dev/null ([#983](https://github.com/SocialGouv/cdtn-admin/issues/983)) ([e47f62f](https://github.com/SocialGouv/cdtn-admin/commit/e47f62f70481195fb969a0e5645ea3804df6c9ff))

## [2.11.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.11.2...v2.11.3) (2023-07-28)

### Bug Fixes

- **alert-cli:** file not found error via github api ([e7285ac](https://github.com/SocialGouv/cdtn-admin/commit/e7285acc2870542db65a3a0d31546092badefadb))

## [2.11.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.11.1...v2.11.2) (2023-07-25)

### Bug Fixes

- 976 admin améliorer la recherche articles des cc + nos contenus à nous ([#978](https://github.com/SocialGouv/cdtn-admin/issues/978)) ([670f897](https://github.com/SocialGouv/cdtn-admin/commit/670f89757c38984af5f948bcc1864be7fefb8a16))
- mettre le titre sur une seule ligne ([#982](https://github.com/SocialGouv/cdtn-admin/issues/982)) ([452f67c](https://github.com/SocialGouv/cdtn-admin/commit/452f67ce2bd8cfcd9e5f15753ce452c35a8c5da7))

## [2.11.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.11.0...v2.11.1) (2023-07-18)

### Bug Fixes

- **1740:** remove from alert-cli and migration ([f0f38a6](https://github.com/SocialGouv/cdtn-admin/commit/f0f38a61f2263bf75e7968d6adf8ab6b9275f374))
- up k8s cronjob apiversion ([#973](https://github.com/SocialGouv/cdtn-admin/issues/973)) ([c0fc745](https://github.com/SocialGouv/cdtn-admin/commit/c0fc745a4e9677383b445e1f598bd9a2c41f0750))

# [2.11.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.10.2...v2.11.0) (2023-07-12)

### Bug Fixes

- **alert-cli:** change `diff` by replacing `github-api` by a local diff ([#972](https://github.com/SocialGouv/cdtn-admin/issues/972)) ([ab1c0cd](https://github.com/SocialGouv/cdtn-admin/commit/ab1c0cdc46e0010279f891ebe13fde3f754fbcd0))
- **alert-cli:** change file formatting ([903b968](https://github.com/SocialGouv/cdtn-admin/commit/903b968a44fe599de3e071bb8f98ee5d045115e5))
- **alert-cli:** improve memory limits ([fe9c685](https://github.com/SocialGouv/cdtn-admin/commit/fe9c68567d4e94996aea61fd2cf82459149f20a8))
- **ui:** move theme-ui components to mui (Home + Alerts) ([#964](https://github.com/SocialGouv/cdtn-admin/issues/964)) ([279b011](https://github.com/SocialGouv/cdtn-admin/commit/279b01167a9f121ef52789f3a17bf558e610524e))
- **workflow:** change credentials ([cc7ab9b](https://github.com/SocialGouv/cdtn-admin/commit/cc7ab9b45952883a552bdd51aa53fc92c980d365))
- **workflow:** replace `azure-pg-user` to `pg-user` ([2507ea9](https://github.com/SocialGouv/cdtn-admin/commit/2507ea9930afd1815ade78f4c159d79948e168e4))
- **workflow:** set hasura for preprod ([0d1447c](https://github.com/SocialGouv/cdtn-admin/commit/0d1447ca637cbb2b2e98d1610e9c2b769bdc17b5))
- **workflow:** set order on job ([91a9f36](https://github.com/SocialGouv/cdtn-admin/commit/91a9f3696da0e4314498539d92078886f45c31b5))
- **workflow:** use preprod for volume ([b236fd5](https://github.com/SocialGouv/cdtn-admin/commit/b236fd5c035dd657406fa9d3c087b3d9cbdb9470))

### Features

- **alert-cli:** add git to docker image ([0eb81b9](https://github.com/SocialGouv/cdtn-admin/commit/0eb81b9b0252ddfc12782d67ed1a38ce90ef5209))
- remove node fetch ([#968](https://github.com/SocialGouv/cdtn-admin/issues/968)) ([8a903ae](https://github.com/SocialGouv/cdtn-admin/commit/8a903ae0bb8dcb62616fc2fb21f0248d585b353e))

## [2.10.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.10.1...v2.10.2) (2023-07-04)

### Bug Fixes

- contributions issues ([#967](https://github.com/SocialGouv/cdtn-admin/issues/967)) ([8bd3e96](https://github.com/SocialGouv/cdtn-admin/commit/8bd3e9656d15d95ed931af7c5445f88ec0ccbe9b))
- **workflow:** change order ([ac54006](https://github.com/SocialGouv/cdtn-admin/commit/ac5400666a87c368f12e1f338d6742a76cd6290c))
- **workflow:** modify name to isolate environment ([933c233](https://github.com/SocialGouv/cdtn-admin/commit/933c233f90462d8f8e61a554de2881575bda7fb5))
- **workflow:** preprod key ([27206ae](https://github.com/SocialGouv/cdtn-admin/commit/27206ae7921b3bea6977502527038a778fe56513))

### Features

- **workflow:** add db cleaner ([12e2b91](https://github.com/SocialGouv/cdtn-admin/commit/12e2b9177d96a1f0b8d956c1b48f22273af669c8))

## [2.10.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.10.0...v2.10.1) (2023-07-03)

### Bug Fixes

- alert-cli secrets ([6a3564a](https://github.com/SocialGouv/cdtn-admin/commit/6a3564a9de03e6edd6101856693c0604483ac37d))

# [2.10.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.9.1...v2.10.0) (2023-07-03)

### Bug Fixes

- **auth:** remove inMemoryToken from `auth` ([#958](https://github.com/SocialGouv/cdtn-admin/issues/958)) ([61a623f](https://github.com/SocialGouv/cdtn-admin/commit/61a623f71efb433daa6dd6ec9c1d9f43167b630e))
- **contributions:** add slug for all idcc (even when starting with 0) ([#961](https://github.com/SocialGouv/cdtn-admin/issues/961)) ([1bb8628](https://github.com/SocialGouv/cdtn-admin/commit/1bb86286b3f5c76c4d1c18d5426ada4ba9331e96))
- **contributions:** make button behavior right on answer form ([#962](https://github.com/SocialGouv/cdtn-admin/issues/962)) ([9bdf988](https://github.com/SocialGouv/cdtn-admin/commit/9bdf988dfbf4e35c40f1067346cc46a50ac75dcb))
- modifier le post restore pour garder les users anonymisés ([#954](https://github.com/SocialGouv/cdtn-admin/issues/954)) ([7f44dc3](https://github.com/SocialGouv/cdtn-admin/commit/7f44dc3c6ffd469fadef37fc33aa5b667636d05d))
- **upgrade:** set node version to 20 ([#939](https://github.com/SocialGouv/cdtn-admin/issues/939)) ([1b1b23e](https://github.com/SocialGouv/cdtn-admin/commit/1b1b23ef111f48ebc790fe075463a1634cd0d69b))
- **workflow:** update backup url + add job to job review ([#957](https://github.com/SocialGouv/cdtn-admin/issues/957)) ([6c613d9](https://github.com/SocialGouv/cdtn-admin/commit/6c613d912ddfe4172b2fa7dc0ee0d80162768da1))

### Features

- **synonyms:** ajout d'un synonyme pour la CC 1486 ([#959](https://github.com/SocialGouv/cdtn-admin/issues/959)) ([8a85d98](https://github.com/SocialGouv/cdtn-admin/commit/8a85d988b597ed2be66615394262c73bf34976d4))

## [2.9.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.9.0...v2.9.1) (2023-06-26)

### Bug Fixes

- **auth:** delete log ([#953](https://github.com/SocialGouv/cdtn-admin/issues/953)) ([8f86d86](https://github.com/SocialGouv/cdtn-admin/commit/8f86d867626c398d8cc172f1582a088c95955a06))
- downgrade theme-ui ([#952](https://github.com/SocialGouv/cdtn-admin/issues/952)) ([1995f55](https://github.com/SocialGouv/cdtn-admin/commit/1995f55e47736f210977ba83decbc2a8ec392c52))

# [2.9.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.8.0...v2.9.0) (2023-06-26)

### Bug Fixes

- **lerna:** config is set with workspaces ([ee0e524](https://github.com/SocialGouv/cdtn-admin/commit/ee0e524b5800f17a62edc540f3a88e7438b0e150))
- **lerna:** config is set with workspaces ([fac786f](https://github.com/SocialGouv/cdtn-admin/commit/fac786f83616d7c47bac4f0230b3279d9fee39b3))
- **lerna:** config is updated ([35a5e98](https://github.com/SocialGouv/cdtn-admin/commit/35a5e984f7cc237f6a0617c4263ed41d74337507))
- **lerna:** modify internals dependencies ([c39b77d](https://github.com/SocialGouv/cdtn-admin/commit/c39b77d65692619463f96b3f5eb51e7b1ea976ef))
- trigger lerna ([5b3d45c](https://github.com/SocialGouv/cdtn-admin/commit/5b3d45c8188b313dfe3720149594a3ae048b8ccc))

### Features

- **dep:** update package.json ([69c69ac](https://github.com/SocialGouv/cdtn-admin/commit/69c69ac26b7ac857d1a06c8bbb80e73811460038))

# [2.8.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.7.1...v2.8.0) (2023-06-26)

### Bug Fixes

- **ci:** correction de la branche de review ([#949](https://github.com/SocialGouv/cdtn-admin/issues/949)) ([eedf525](https://github.com/SocialGouv/cdtn-admin/commit/eedf525fc7153c08e403a42f5e4b0e322d524e0a))
- **code:** clean-up de parties du css and extraction de certaines logiques métiers dans des fichiers séparée ([#929](https://github.com/SocialGouv/cdtn-admin/issues/929)) ([5fb6add](https://github.com/SocialGouv/cdtn-admin/commit/5fb6add6506877ab1cb5457a8f631225e56b6f31))
- **contribs page:** add slug to cc in contribs answer so we can show a link on the contrib page on the frontend ([#946](https://github.com/SocialGouv/cdtn-admin/issues/946)) ([5517722](https://github.com/SocialGouv/cdtn-admin/commit/5517722a4ff9d472c7e2a51cf3a81b42da415bcc))
- **contributions:** bug d'affichage des commentaires ([#941](https://github.com/SocialGouv/cdtn-admin/issues/941)) ([839c784](https://github.com/SocialGouv/cdtn-admin/commit/839c784afff297af6c9e7d2d50472f8afa369647))
- remove mui-labs ([#948](https://github.com/SocialGouv/cdtn-admin/issues/948)) ([c52cbec](https://github.com/SocialGouv/cdtn-admin/commit/c52cbec12e82aa585f205f235d8a94f9dece35d7))
- **workflow:** delete trivy scanner ([bd7c866](https://github.com/SocialGouv/cdtn-admin/commit/bd7c8667959eb20195aba190dad815208d77a854))

### Features

- ajout des migrations pour l'importation des références ([#937](https://github.com/SocialGouv/cdtn-admin/issues/937)) ([484840f](https://github.com/SocialGouv/cdtn-admin/commit/484840f29ea849743115e74b0303a44910e0fa5f))
- **contributions:** edit references labels ([#935](https://github.com/SocialGouv/cdtn-admin/issues/935)) ([ad63b82](https://github.com/SocialGouv/cdtn-admin/commit/ad63b82bd1723134744d05332ee80073fda35dc4))
- **contributions:** mise à jour des tables de références legi et kali pour ajouter une colonne label ([#934](https://github.com/SocialGouv/cdtn-admin/issues/934)) ([fc06279](https://github.com/SocialGouv/cdtn-admin/commit/fc06279cbc2d19bce6ca0b0b03849952cabaed98))
- implement filter on most recent article refs ([#942](https://github.com/SocialGouv/cdtn-admin/issues/942)) ([9d8f52a](https://github.com/SocialGouv/cdtn-admin/commit/9d8f52ab356296b775c2cccf432c4f9c4bea0957))
- **workflow:** add auto deploy on all branch except dependabot ([f83dd0f](https://github.com/SocialGouv/cdtn-admin/commit/f83dd0fb813544a8d5f09bf636f90e11fa9cdfe3))
- **workflow:** add cache directly thanks to github action ([a57159d](https://github.com/SocialGouv/cdtn-admin/commit/a57159db863ad59bd49f774538fb7f7cd8afc943))

## [2.7.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.7.0...v2.7.1) (2023-06-01)

### Bug Fixes

- **dila-api-client:** upgrade to latest version ([#922](https://github.com/SocialGouv/cdtn-admin/issues/922)) ([d19fe83](https://github.com/SocialGouv/cdtn-admin/commit/d19fe830171b107c15702308fc5380334fe26810))

# [2.7.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.6.1...v2.7.0) (2023-05-30)

### Bug Fixes

- **deps:** update dependency node-fetch to v2.6.7 [security] ([#770](https://github.com/SocialGouv/cdtn-admin/issues/770)) ([935eb0d](https://github.com/SocialGouv/cdtn-admin/commit/935eb0d654f888327729af7ecffbee950fff6313))
- **ingester:** clean-up ingester always download packages and add feature to force update ([#910](https://github.com/SocialGouv/cdtn-admin/issues/910)) ([639784a](https://github.com/SocialGouv/cdtn-admin/commit/639784ae72d9f5924d3ec9499945b0c7bc96699b))

### Features

- 895 outil de contrib création page édition réponses ([#903](https://github.com/SocialGouv/cdtn-admin/issues/903)) ([4b2f5d4](https://github.com/SocialGouv/cdtn-admin/commit/4b2f5d4735c797b7e049e6908c5256200e7e0c4e)), closes [#907](https://github.com/SocialGouv/cdtn-admin/issues/907)
- implementation contribution list ([#897](https://github.com/SocialGouv/cdtn-admin/issues/897)) ([1643d85](https://github.com/SocialGouv/cdtn-admin/commit/1643d853ab9cfbb61bde03394aaf60adade968d4)), closes [#912](https://github.com/SocialGouv/cdtn-admin/issues/912) [#907](https://github.com/SocialGouv/cdtn-admin/issues/907) [#913](https://github.com/SocialGouv/cdtn-admin/issues/913) [#915](https://github.com/SocialGouv/cdtn-admin/issues/915) [#916](https://github.com/SocialGouv/cdtn-admin/issues/916)
- **workflow:** ajout du workflow quality sur master ([0ba5935](https://github.com/SocialGouv/cdtn-admin/commit/0ba59358845f6d086f97ad59c2604d5d9137e50f))

## [2.6.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.6.0...v2.6.1) (2023-05-04)

### Bug Fixes

- update docker version ([#909](https://github.com/SocialGouv/cdtn-admin/issues/909)) ([1b23aab](https://github.com/SocialGouv/cdtn-admin/commit/1b23aab0b5ee1c2edff307579f85a6758862858a))

# [2.6.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.5.4...v2.6.0) (2023-05-04)

### Bug Fixes

- **infra:** change prod performance ([#891](https://github.com/SocialGouv/cdtn-admin/issues/891)) ([1025ee4](https://github.com/SocialGouv/cdtn-admin/commit/1025ee4dec1510a2dee138331a8eeb8d873c7990))

### Features

- add logs on sitemap endpoint ([#908](https://github.com/SocialGouv/cdtn-admin/issues/908)) ([3c48450](https://github.com/SocialGouv/cdtn-admin/commit/3c48450028296e1e1dbbabf4e4075b4a11e60fce))

## [2.5.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.5.3...v2.5.4) (2023-03-23)

### Bug Fixes

- build error for frontend ([#889](https://github.com/SocialGouv/cdtn-admin/issues/889)) ([620ffbb](https://github.com/SocialGouv/cdtn-admin/commit/620ffbbb98146c210b6b56ba7f5718aa5ab5b419))
- **glossaire:** remove check for webcomponent tags as we insert them all together in one time ([#882](https://github.com/SocialGouv/cdtn-admin/issues/882)) ([02b20b7](https://github.com/SocialGouv/cdtn-admin/commit/02b20b73d476895e1be6d5b2a04cb1fc62d0a2e9))
- **hasura:** add config yaml for cli ([#884](https://github.com/SocialGouv/cdtn-admin/issues/884)) ([2c28b8a](https://github.com/SocialGouv/cdtn-admin/commit/2c28b8aeb28b264b0329f53a4e64b0cc86a442f6))
- reduction des logs audits ([#888](https://github.com/SocialGouv/cdtn-admin/issues/888)) ([6f9ec89](https://github.com/SocialGouv/cdtn-admin/commit/6f9ec890016e1ce230607d3e7ddeb80d5edece18))

## [2.5.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.5.2...v2.5.3) (2023-03-02)

### Features

- update ips ([#883](https://github.com/SocialGouv/cdtn-admin/issues/883)) ([c048d7a](https://github.com/SocialGouv/cdtn-admin/commit/c048d7a3a44f414d44987f47ae763fe9e991d70e))

## [2.5.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.5.1...v2.5.2) (2023-02-23)

### Bug Fixes

- amélioration des performances dans la génération des tooltips ([#869](https://github.com/SocialGouv/cdtn-admin/issues/869)) ([3dd4450](https://github.com/SocialGouv/cdtn-admin/commit/3dd4450d0e1aabb27f84b069bc95971c50e9de25))
- **docker-compose:** add volume for `elasticsearch` to keep data in dev mode ([#880](https://github.com/SocialGouv/cdtn-admin/issues/880)) ([39cd0f0](https://github.com/SocialGouv/cdtn-admin/commit/39cd0f0889a0d5286e384e6f0cfc89ba07fdc4cf))

## [2.5.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.5.0...v2.5.1) (2023-02-10)

### Bug Fixes

- **hasura:** set migration and metadata folder in dockerfile ([#879](https://github.com/SocialGouv/cdtn-admin/issues/879)) ([24eae67](https://github.com/SocialGouv/cdtn-admin/commit/24eae674456516478a28755e9317f5c26eaf4924))

# [2.5.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.4.5...v2.5.0) (2023-02-10)

### Bug Fixes

- ci deactivate concurrency ([57c70e5](https://github.com/SocialGouv/cdtn-admin/commit/57c70e53f8e8c31002f8c5c497f95a102335a622))
- deactivate ([#866](https://github.com/SocialGouv/cdtn-admin/issues/866)) ([d46ee2e](https://github.com/SocialGouv/cdtn-admin/commit/d46ee2eeec71dc2b78f64eb8de065b5ae6a6ba34))
- deactivate drop-db ([bd82f7c](https://github.com/SocialGouv/cdtn-admin/commit/bd82f7cc2d6a04cdde668ea81e70ef208a6e6310))
- pre-deploy cleaner ([5304887](https://github.com/SocialGouv/cdtn-admin/commit/5304887931f4b970d073745789c54f7b5ffe0af0))
- up .dockerignore ([451b57c](https://github.com/SocialGouv/cdtn-admin/commit/451b57c5de9de0e8b0d85746897e77b5b87dd706))
- up kontinuous ([2e9a308](https://github.com/SocialGouv/cdtn-admin/commit/2e9a308adc5b4e35a19791b8d0542c9b993f9c1a))
- up kontinuous share volumes ([445ff0e](https://github.com/SocialGouv/cdtn-admin/commit/445ff0e49c74c6e69309a9df678a8818744fb234))
- upgrade kontinuous workflows ([#865](https://github.com/SocialGouv/cdtn-admin/issues/865)) ([98c921c](https://github.com/SocialGouv/cdtn-admin/commit/98c921caddcf47df0210a6f35344aa885a926981))

### Features

- implémentation de la désactivation de compte utilisateur ([#870](https://github.com/SocialGouv/cdtn-admin/issues/870)) ([a336477](https://github.com/SocialGouv/cdtn-admin/commit/a33647702d52fbb1e0ba668ded522a733fa669b7))

## [2.4.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.4.4...v2.4.5) (2022-12-28)

### Bug Fixes

- empty commit ([3b69aa6](https://github.com/SocialGouv/cdtn-admin/commit/3b69aa6851cb645f3f44b066b947747e6e92b589))
- empty commit ([704b385](https://github.com/SocialGouv/cdtn-admin/commit/704b3859c9db8e13284270e6b0ca7f440512f059))

## [2.4.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.4.3...v2.4.4) (2022-12-16)

### Bug Fixes

- **ci:** ajout de replicas ([abafa2e](https://github.com/SocialGouv/cdtn-admin/commit/abafa2e59bb2f108cafaa473f6b381ce77913419))
- memory hasura ([9a809b7](https://github.com/SocialGouv/cdtn-admin/commit/9a809b7155743fef8649a0659091a99f1fa7e836))
- performance ([9a3c957](https://github.com/SocialGouv/cdtn-admin/commit/9a3c957b1ae0527d3452371e015b202cb2002490))

## [2.4.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.4.2...v2.4.3) (2022-12-16)

### Bug Fixes

- cronjobs images targets ([#861](https://github.com/SocialGouv/cdtn-admin/issues/861)) ([0e371c2](https://github.com/SocialGouv/cdtn-admin/commit/0e371c2943575ba1f9630034cecd65b469634268))
- perf ([429fef1](https://github.com/SocialGouv/cdtn-admin/commit/429fef1e36864966e29b819b7f28778c9128502b))

## [2.4.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.4.1...v2.4.2) (2022-12-15)

### Bug Fixes

- **ci:** environment variable ([#860](https://github.com/SocialGouv/cdtn-admin/issues/860)) ([8aad1e3](https://github.com/SocialGouv/cdtn-admin/commit/8aad1e38ca554f891a81cd8a338f81ec08401fc6))

## [2.4.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.4.0...v2.4.1) (2022-12-15)

### Bug Fixes

- ci prod workflow ([3a647e8](https://github.com/SocialGouv/cdtn-admin/commit/3a647e8e10b6fcb0cb3a2f6fb5f4cddda681f0df))

# [2.4.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.3.8...v2.4.0) (2022-12-15)

### Bug Fixes

- Balise & glossaire ([#849](https://github.com/SocialGouv/cdtn-admin/issues/849)) ([d14595f](https://github.com/SocialGouv/cdtn-admin/commit/d14595f2b284367cf734962a49c65610b64f1e27))
- **fiches-sp:** bug dans la suppression des fiches SP ([#852](https://github.com/SocialGouv/cdtn-admin/issues/852)) ([30d4571](https://github.com/SocialGouv/cdtn-admin/commit/30d457193a7fa75693bb2e2bb63f51860337ca37))
- **security:** hasura version ([#855](https://github.com/SocialGouv/cdtn-admin/issues/855)) ([88514c6](https://github.com/SocialGouv/cdtn-admin/commit/88514c6d2f1c3d328137355994892ecb87cf4687))

### Features

- replace `kube-workflow` by `kontinuous` ([#859](https://github.com/SocialGouv/cdtn-admin/issues/859)) ([24057cc](https://github.com/SocialGouv/cdtn-admin/commit/24057cc8ee5592548e3d13b2c22aba9c39f386b2))

## [2.3.8](https://github.com/SocialGouv/cdtn-admin/compare/v2.3.7...v2.3.8) (2022-12-07)

### Features

- **lerna:** upgrade to latest ([#854](https://github.com/SocialGouv/cdtn-admin/issues/854)) ([e9fcabe](https://github.com/SocialGouv/cdtn-admin/commit/e9fcabe30335bbafa7cb30dc82db1ab8a12d167d))

## [2.3.7](https://github.com/SocialGouv/cdtn-admin/compare/v2.3.6...v2.3.7) (2022-12-06)

### Bug Fixes

- **npm:** token has been set ([a7085dc](https://github.com/SocialGouv/cdtn-admin/commit/a7085dc2f082ca2fe38a5dc4576b1f287f1583ba))

## [2.3.6](https://github.com/SocialGouv/cdtn-admin/compare/v2.3.5...v2.3.6) (2022-12-06)

### Bug Fixes

- **ingester:** sql script + documentation ([#847](https://github.com/SocialGouv/cdtn-admin/issues/847)) ([a806afe](https://github.com/SocialGouv/cdtn-admin/commit/a806afe72f8e5d548b92e2d6194746e3e111085d))
- node engines ([69f344b](https://github.com/SocialGouv/cdtn-admin/commit/69f344b82807f4d66593f69b7c1b580a8d413527))
- node version ([ffcf69e](https://github.com/SocialGouv/cdtn-admin/commit/ffcf69e806db30447b9442e0bdb2b05fe7dbb993))
- **roles:** ajout du role admin pour dev ([#848](https://github.com/SocialGouv/cdtn-admin/issues/848)) ([0301d4b](https://github.com/SocialGouv/cdtn-admin/commit/0301d4bfb195e1599dc88419ac639c42726fa186))
- **security:** change token npm ([#846](https://github.com/SocialGouv/cdtn-admin/issues/846)) ([9d667c2](https://github.com/SocialGouv/cdtn-admin/commit/9d667c2cdea23e7ef192cfee27d17e0ead02f644))

## [2.3.5](https://github.com/SocialGouv/cdtn-admin/compare/v2.3.4...v2.3.5) (2022-11-08)

### Bug Fixes

- **ci:** deprecated `set-output` fixed ([#834](https://github.com/SocialGouv/cdtn-admin/issues/834)) ([9786aa2](https://github.com/SocialGouv/cdtn-admin/commit/9786aa2cf19d73f4faaaf235e5fee9e2723262f8))

### Features

- ajout de la fonctionnalité d'ordonancement pour outils ([#843](https://github.com/SocialGouv/cdtn-admin/issues/843)) ([874243d](https://github.com/SocialGouv/cdtn-admin/commit/874243d511d14ab1cc078fe20c662fb6a48d9112))

## [2.3.4](https://github.com/SocialGouv/cdtn-admin/compare/v2.3.3...v2.3.4) (2022-10-13)

### Bug Fixes

- **kube-workflow:** min cpu limits ([#833](https://github.com/SocialGouv/cdtn-admin/issues/833)) ([7de1b17](https://github.com/SocialGouv/cdtn-admin/commit/7de1b173382897490d91b9730869480090e8afd5))

## [2.3.3](https://github.com/SocialGouv/cdtn-admin/compare/v2.3.2...v2.3.3) (2022-10-12)

**Note:** Version bump only for package cdtn-admin

## [2.3.2](https://github.com/SocialGouv/cdtn-admin/compare/v2.3.1...v2.3.2) (2022-10-12)

### Bug Fixes

- **permissions:** ajout des permissions sur les tables dans le schéma v1 ([#830](https://github.com/SocialGouv/cdtn-admin/issues/830)) ([110f989](https://github.com/SocialGouv/cdtn-admin/commit/110f989095ffcc8f063794b27883e39cc37a3606))
- update MCAS proxy adresses ([18aafca](https://github.com/SocialGouv/cdtn-admin/commit/18aafca34d21e3acd9ab286f9fc52ad48f49d286))

## [2.3.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.3.0...v2.3.1) (2022-10-10)

### Bug Fixes

- add a new ip to whitelist ([#829](https://github.com/SocialGouv/cdtn-admin/issues/829)) ([f0eaf38](https://github.com/SocialGouv/cdtn-admin/commit/f0eaf38a312f9a0e2d5bcb2ec84a6444aa28991f))
- **ccn:** add default effectif / update ccn stopword and synos ([#827](https://github.com/SocialGouv/cdtn-admin/issues/827)) ([352d66d](https://github.com/SocialGouv/cdtn-admin/commit/352d66d13deca01296b9d789ea2dcaf0eaed079e)), closes [#4440](https://github.com/SocialGouv/cdtn-admin/issues/4440)

# [2.3.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.2.0...v2.3.0) (2022-10-06)

### Bug Fixes

- contrib edition ([#816](https://github.com/SocialGouv/cdtn-admin/issues/816)) ([b4bb2b3](https://github.com/SocialGouv/cdtn-admin/commit/b4bb2b3025b94174b9e55a647137fea370d2a680))
- **contrib:** bug sur l'ajout d'un commentaire et suppression d'une réf ([#818](https://github.com/SocialGouv/cdtn-admin/issues/818)) ([971cf8f](https://github.com/SocialGouv/cdtn-admin/commit/971cf8f9244f8d30977a2f49bf6e5c6847ad5332))
- **covisits:** update ES logs reading mechanism ([#823](https://github.com/SocialGouv/cdtn-admin/issues/823)) ([ff9e50b](https://github.com/SocialGouv/cdtn-admin/commit/ff9e50b1687130fce0b65da4cc5e29d4899b51fb))
- **ingester:** ajout de feature qui permet de désactiver certaines parties du processus d'export ([#824](https://github.com/SocialGouv/cdtn-admin/issues/824)) ([4e22dbd](https://github.com/SocialGouv/cdtn-admin/commit/4e22dbd6c4a7efc8bc96239bfa7a8d0deabcd982))
- **ingress:** add new VPN IPs ([#822](https://github.com/SocialGouv/cdtn-admin/issues/822)) ([619a5cd](https://github.com/SocialGouv/cdtn-admin/commit/619a5cd543c728408e104ba032410c6649cfb5b9))
- remove powered by header ([#819](https://github.com/SocialGouv/cdtn-admin/issues/819)) ([fe57b40](https://github.com/SocialGouv/cdtn-admin/commit/fe57b40a2e826f0e9064677492394d3fdafa93ff))
- **secu:** sanitize upload to avoid xss attack ([#813](https://github.com/SocialGouv/cdtn-admin/issues/813)) ([d571729](https://github.com/SocialGouv/cdtn-admin/commit/d571729b1199f2acf49dd7ba6eb0737c7fdafbf2))

### Features

- use super user instead of hasura admin role ([#812](https://github.com/SocialGouv/cdtn-admin/issues/812)) ([5c9ba5b](https://github.com/SocialGouv/cdtn-admin/commit/5c9ba5bbff245d832a6e3bffbd3afce6278d82d0))

# [2.2.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.1.0...v2.2.0) (2022-09-05)

### Bug Fixes

- password update email not throwing ([#811](https://github.com/SocialGouv/cdtn-admin/issues/811)) ([6e835eb](https://github.com/SocialGouv/cdtn-admin/commit/6e835eb300f5682e2e0b7722a812d8a8275adcee))

### Features

- add questionnaire field ([#807](https://github.com/SocialGouv/cdtn-admin/issues/807)) ([81a600b](https://github.com/SocialGouv/cdtn-admin/commit/81a600b2ac0587928c54d4fe97a589e529ae9b8f))
- add validation to password change ([#798](https://github.com/SocialGouv/cdtn-admin/issues/798)) ([0fd5d32](https://github.com/SocialGouv/cdtn-admin/commit/0fd5d329badcf5b9831b82a1bf894a7d00f1d7a1))

# [2.1.0](https://github.com/SocialGouv/cdtn-admin/compare/v2.0.1...v2.1.0) (2022-09-02)

### Features

- **headers:** add security headers to frontend and contributions ([#802](https://github.com/SocialGouv/cdtn-admin/issues/802)) ([11381f2](https://github.com/SocialGouv/cdtn-admin/commit/11381f23b30f341b3c665ad6be68c2edf5c45cb1))

## [2.0.1](https://github.com/SocialGouv/cdtn-admin/compare/v2.0.0...v2.0.1) (2022-08-29)

### Bug Fixes

- **api:** limit uploadable extensions ([#794](https://github.com/SocialGouv/cdtn-admin/issues/794)) ([6f28030](https://github.com/SocialGouv/cdtn-admin/commit/6f280303ecd3611df9d694438942cc1a56202fab))
- **sitemaps:** Upload sitemap to the wrong azure container ([#799](https://github.com/SocialGouv/cdtn-admin/issues/799)) ([0d9e7d4](https://github.com/SocialGouv/cdtn-admin/commit/0d9e7d429cbc15a2b79580cc57e7e4659908a4e0))

# [2.0.0](https://github.com/SocialGouv/cdtn-admin/compare/v1.20.0...v2.0.0) (2022-08-17)

- feat(contribution)!: the generic answer has a null agreement id (#778) ([9776b8c](https://github.com/SocialGouv/cdtn-admin/commit/9776b8ca541d3a79ef0b714d598e2cb32414490e)), closes [#778](https://github.com/SocialGouv/cdtn-admin/issues/778)

### BREAKING CHANGES

- database schema

# [1.20.0](https://github.com/SocialGouv/cdtn-admin/compare/v1.19.2...v1.20.0) (2022-08-17)

### Features

- ajout de blocs multiple dans les sections admin page info ([#785](https://github.com/SocialGouv/cdtn-admin/issues/785)) ([a2e7894](https://github.com/SocialGouv/cdtn-admin/commit/a2e7894d306fa7d378bd7268d4da514befd4f30b)), closes [#789](https://github.com/SocialGouv/cdtn-admin/issues/789) [#786](https://github.com/SocialGouv/cdtn-admin/issues/786) [#795](https://github.com/SocialGouv/cdtn-admin/issues/795)

## [1.19.2](https://github.com/SocialGouv/cdtn-admin/compare/v1.19.1...v1.19.2) (2022-07-21)

### Bug Fixes

- bug page à la une ([#787](https://github.com/SocialGouv/cdtn-admin/issues/787)) ([2784b82](https://github.com/SocialGouv/cdtn-admin/commit/2784b82fcc6c47c6aad33542994afe7f6e43c4ab))

## [1.19.1](https://github.com/SocialGouv/cdtn-admin/compare/v1.19.0...v1.19.1) (2022-07-21)

### Bug Fixes

- display/save prequalified contents ([#786](https://github.com/SocialGouv/cdtn-admin/issues/786)) ([d4ca12e](https://github.com/SocialGouv/cdtn-admin/commit/d4ca12eed554fb113cfafe6f6e4057fea0133aa8))

# [1.19.0](https://github.com/SocialGouv/cdtn-admin/compare/v1.18.2...v1.19.0) (2022-07-08)

### Bug Fixes

- **contribution:** correction sur les échecs d'authentification ([#782](https://github.com/SocialGouv/cdtn-admin/issues/782)) ([6e714ae](https://github.com/SocialGouv/cdtn-admin/commit/6e714aed9db6ad633edbf8b862c302ca093d9740))

### Features

- Ajout du paramètre d'affichage en onglet/accordéon des contenus info ([#780](https://github.com/SocialGouv/cdtn-admin/issues/780)) ([855a581](https://github.com/SocialGouv/cdtn-admin/commit/855a58148226682a44b67215f02d5b8f38112034))

## [1.18.2](https://github.com/SocialGouv/cdtn-admin/compare/v1.18.1...v1.18.2) (2022-06-16)

### Bug Fixes

- **workflow:** release github ([c94e6e1](https://github.com/SocialGouv/cdtn-admin/commit/c94e6e1c9672c5ec8f27f9711ce16b8f7453555a))

## [1.18.1](https://github.com/SocialGouv/cdtn-admin/compare/v1.18.0...v1.18.1) (2022-06-09)

### Bug Fixes

- **contribution:** ingest only published contribution ([#775](https://github.com/SocialGouv/cdtn-admin/issues/775)) ([5ee8a1c](https://github.com/SocialGouv/cdtn-admin/commit/5ee8a1c760182b9746d3e6d8f95d7505b4e492e4))

# [1.18.0](https://github.com/SocialGouv/cdtn-admin/compare/v1.17.2...v1.18.0) (2022-06-07)

### Bug Fixes

- **contribution:** add trigger to update the updated_at field ([#774](https://github.com/SocialGouv/cdtn-admin/issues/774)) ([4429c25](https://github.com/SocialGouv/cdtn-admin/commit/4429c256e9c5c3d2962c6b38bb9d6b5abd018491))

### Features

- **ingester:** use the new contribution data ([#772](https://github.com/SocialGouv/cdtn-admin/issues/772)) ([a4b4815](https://github.com/SocialGouv/cdtn-admin/commit/a4b4815d8fb2ecdf3face53e18a78baad83e2c84))

## [1.17.2](https://github.com/SocialGouv/cdtn-admin/compare/v1.17.1...v1.17.2) (2022-06-06)

### Bug Fixes

- **ingester:** parents is not default exported anymore ([#771](https://github.com/SocialGouv/cdtn-admin/issues/771)) ([2a7f1a0](https://github.com/SocialGouv/cdtn-admin/commit/2a7f1a006c770d7b4190d137b538ca052fd94c16))

## [1.17.1](https://github.com/SocialGouv/cdtn-admin/compare/v1.17.0...v1.17.1) (2022-06-02)

### Bug Fixes

- **alert:** correction suite aux problèmes sur les jobs ([#769](https://github.com/SocialGouv/cdtn-admin/issues/769)) ([d89be61](https://github.com/SocialGouv/cdtn-admin/commit/d89be6101fa3a78affc0543e600887e491690cd2))

# [1.17.0](https://github.com/SocialGouv/cdtn-admin/compare/v1.16.8...v1.17.0) (2022-06-01)

### Features

- migration de l'outil de contrib ([#766](https://github.com/SocialGouv/cdtn-admin/issues/766)) ([3fe04a7](https://github.com/SocialGouv/cdtn-admin/commit/3fe04a7bfb7f58b3a0227a18a1999aebabe109c5))

## [1.16.8](https://github.com/SocialGouv/cdtn-admin/compare/v1.16.7...v1.16.8) (2022-05-18)

### Bug Fixes

- remove eslogs ([1246df9](https://github.com/SocialGouv/cdtn-admin/commit/1246df9065e67b6f9c242505e101f8e05cedad4e))
- remove unused job ([c161423](https://github.com/SocialGouv/cdtn-admin/commit/c161423d488711c88698844932708b32de454bab))

## [1.16.7](https://github.com/SocialGouv/cdtn-admin/compare/v1.16.6...v1.16.7) (2022-05-17)

### Bug Fixes

- env prod ([2376e99](https://github.com/SocialGouv/cdtn-admin/commit/2376e998b25801d53ba0a8dedf9ddf117eb952c0))

## [1.16.6](https://github.com/SocialGouv/cdtn-admin/compare/v1.16.5...v1.16.6) (2022-05-17)

### Bug Fixes

- iso alert preprod / prod ([2798a24](https://github.com/SocialGouv/cdtn-admin/commit/2798a246958fc35ae4424ccb7fd0a1389ebfd08e))

### Features

- remove releaserc ([39a7907](https://github.com/SocialGouv/cdtn-admin/commit/39a7907a183703a4b85015451b3d3bb294830dbb))

## [1.16.5](https://github.com/SocialGouv/cdtn-admin/compare/v1.16.4...v1.16.5) (2022-05-17)

### Bug Fixes

- alert ([8802a50](https://github.com/SocialGouv/cdtn-admin/commit/8802a507f516c9d7462ca8b3095e6c146034983e))
- alerting ([1530a8f](https://github.com/SocialGouv/cdtn-admin/commit/1530a8fff8372eeea2133d06dbf3cf061d6f4bea))
- dep ([a1552f4](https://github.com/SocialGouv/cdtn-admin/commit/a1552f4a57d31a81f3d3e2bfbd07bbbc482dd413))
- docker ([d9917bf](https://github.com/SocialGouv/cdtn-admin/commit/d9917bf659824a94dca1644c960799441755db14))
- docker ([4541d19](https://github.com/SocialGouv/cdtn-admin/commit/4541d19abd25798ec084d550ee6733dcc14e4787))
- droit ([81bce34](https://github.com/SocialGouv/cdtn-admin/commit/81bce343fd424f180d0dbcb6fb26a8074bb283e7))
- droit ([0613a94](https://github.com/SocialGouv/cdtn-admin/commit/0613a9448ea1e04142740d668a64ba175b8b3859))
- droit ([995ef7c](https://github.com/SocialGouv/cdtn-admin/commit/995ef7ccd55aac5521d683e7996c22161e748d48))
- droit ([0e80318](https://github.com/SocialGouv/cdtn-admin/commit/0e803185f8ad7e29bd9babe593e7030c4109405b))
- droittttt ([cd324ad](https://github.com/SocialGouv/cdtn-admin/commit/cd324ad7ad04fc88f8d8b423d6d76e3f5a9ee47c))
- folder ([b6ca292](https://github.com/SocialGouv/cdtn-admin/commit/b6ca292e64dd9297fd7ad34e4e9cf7ffcb4112c2))
- image ([37c3741](https://github.com/SocialGouv/cdtn-admin/commit/37c3741109c5cc44c8c7cf4863580a4a1d0554a2))
- image ([97ab7f9](https://github.com/SocialGouv/cdtn-admin/commit/97ab7f99deb7599b8bb266d4ff9735bde5fb493d))
- ingester ([4fbdc3b](https://github.com/SocialGouv/cdtn-admin/commit/4fbdc3be4e11c0fcbc14fa5afa269153c072ac2e))
- ingester encore ([1710697](https://github.com/SocialGouv/cdtn-admin/commit/1710697946f10d1f3a52afcfbdd74eb9c97fbb6d))
- ip whitelist ([30799b4](https://github.com/SocialGouv/cdtn-admin/commit/30799b4dc9c982461b6ae89b2702db660108c6c3))
- job ([a0ee0be](https://github.com/SocialGouv/cdtn-admin/commit/a0ee0be53088da3f084513daebc3231d32f7a0b2))
- job ([6c2a6d4](https://github.com/SocialGouv/cdtn-admin/commit/6c2a6d41d95a43bf8feeae9a34afe7f687577909))
- policy ([c6ec6d4](https://github.com/SocialGouv/cdtn-admin/commit/c6ec6d4a371a1bcf16ddbeb34d052e3674c7a020))

## [1.16.4](https://github.com/SocialGouv/cdtn-admin/compare/v1.16.3...v1.16.4) (2022-05-17)

### Bug Fixes

- remove whitelist ([1ee2409](https://github.com/SocialGouv/cdtn-admin/commit/1ee24095b7b43371eaaeef2e97a08aaf5f093ff7))

## [1.16.3](https://github.com/SocialGouv/cdtn-admin/compare/v1.16.2...v1.16.3) (2022-05-16)

**Note:** Version bump only for package cdtn-admin

## [1.16.2](https://github.com/SocialGouv/cdtn-admin/compare/v1.16.1...v1.16.2) (2022-05-16)

### Bug Fixes

- cred ([31b7dd3](https://github.com/SocialGouv/cdtn-admin/commit/31b7dd3541a8f5b76d3197db262739849eb3a2c6))
- cred ([0ea2054](https://github.com/SocialGouv/cdtn-admin/commit/0ea20540f8d4aea71abd7c4da039d9612008fdd6))
- credentials ([dfc8280](https://github.com/SocialGouv/cdtn-admin/commit/dfc828031566eeb773eb85bfca94d05ff66eb42b))
- emptydir ([95ca9cb](https://github.com/SocialGouv/cdtn-admin/commit/95ca9cb36a4e64f17db3444b2fae062a73bba7e1))
- port ([0a3443f](https://github.com/SocialGouv/cdtn-admin/commit/0a3443fe13bef3bb2527dfb8a3e1e6a508e003a7))
- preprod ([f9da4b3](https://github.com/SocialGouv/cdtn-admin/commit/f9da4b346c76a24ef84fc563d767df3eba7200b8))

## [1.16.1](https://github.com/SocialGouv/cdtn-admin/compare/v1.16.0...v1.16.1) (2022-05-16)

### Bug Fixes

- job ([5892735](https://github.com/SocialGouv/cdtn-admin/commit/58927353cad0eb1d0f9c2173dbe3a6d957a377e6))
- job ingester ([76e2ce2](https://github.com/SocialGouv/cdtn-admin/commit/76e2ce2ae3a11de2c29cdb24a6456fb9d5038f88))
- remove unused document ([413d2f9](https://github.com/SocialGouv/cdtn-admin/commit/413d2f9128cb6636131cfea311a2ece30ea8ed92))

# [1.16.0](https://github.com/SocialGouv/cdtn-admin/compare/v1.15.1...v1.16.0) (2022-05-12)

### Bug Fixes

- api url ([85d782d](https://github.com/SocialGouv/cdtn-admin/commit/85d782d18906e76eb42a9ae99f1f803f9f2c8a9a))
- api url ([c5ddd57](https://github.com/SocialGouv/cdtn-admin/commit/c5ddd574b4e6c9c3cab7f56af49c0216e7a3c533))
- preprod url ([ac1f7f9](https://github.com/SocialGouv/cdtn-admin/commit/ac1f7f98c014b47ef4e16a185d0997dfed99c414))
- preprod url ([43f4e98](https://github.com/SocialGouv/cdtn-admin/commit/43f4e9837c034bc3dcb8a13f535c15e3adfb5918))
- secret ([25f0871](https://github.com/SocialGouv/cdtn-admin/commit/25f08717faf8a857c53767c469c3adfa48d3174a))
- security ([89b57c1](https://github.com/SocialGouv/cdtn-admin/commit/89b57c1107951cb9c42de1a5852a66a65349a8fa))
- security ([ebdd633](https://github.com/SocialGouv/cdtn-admin/commit/ebdd63351c254d90f880298699c9bd8f75461c21))
- url ([684d4fc](https://github.com/SocialGouv/cdtn-admin/commit/684d4fc992aeb1d0011e832704dcdd7371db1886))
- url ([2b24f73](https://github.com/SocialGouv/cdtn-admin/commit/2b24f73edb30092a732b2e7f965741840640426f))
- workflow ([183a21b](https://github.com/SocialGouv/cdtn-admin/commit/183a21bfd2df674f7c6b0b51f2369dd3237beb41))

### Features

- deactivation ([3b35fdf](https://github.com/SocialGouv/cdtn-admin/commit/3b35fdfac2f6ca6b8010dc082d6821bcf9a30df8))
- **workflow:** add preprod + prod ([#763](https://github.com/SocialGouv/cdtn-admin/issues/763)) ([77c8f1f](https://github.com/SocialGouv/cdtn-admin/commit/77c8f1f9679c3082d5a6d3c54eddfdce72a24557))
- migration from gitlab to github ([#730](https://github.com/SocialGouv/cdtn-admin/issues/730)) ([4c6dd02](https://github.com/SocialGouv/cdtn-admin/commit/4c6dd027364b0eb31a0d7ae8ddc6c080399e6317))
