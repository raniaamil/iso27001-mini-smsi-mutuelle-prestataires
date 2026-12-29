# Mini-SMSI ISO 27001 : une mutuelle face à ses prestataires

Mini-SMSI ISO 27001:2022 allégé de Mamori, une mutuelle inventée pour ces projets, centré sur les prestataires : il prolonge l'étude EBIOS RM du projet P2 (dépôt public : https://github.com/raniaamil/ebios-rm-mutuelle-prestataires).

Version 0.1 · décembre 2026

Auteure : Rania – [LinkedIn](https://www.linkedin.com/in/rania-amil/)

## En deux minutes

Le risque R.04, un ransomware sur la plateforme de l'opérateur de tiers payant, est au niveau Élevé : il dépasse le seuil de tolérance. La Direction le tolère jusqu'au 30/06/2027 (décision non signée à ce jour).

La mesure choisie, M1, ajoute aux contrats des prestataires des clauses de sécurité et de notification d'incident. Elle est due le 31/03/2027 et portée par le RSSI. La preuve attendue est un avenant signé avec trois clauses : alerte en cas d'incident (4 h après la détection, détails sous 24 h), déclaration des sous-traitants, droit d'audit.

L'opérateur envoie une lettre et ses conditions générales, sans avenant. Une déclaration n'est pas une preuve : M1 reste ouverte et R.04 reste Élevé. La Direction saisit la direction de l'opérateur et demande l'avenant avant le 30/06/2027. Sans signature à cette date, l'étude concrète d'un remplacement de l'opérateur est lancée.

## Contenu du dépôt

| Élément | Contenu |
|---|---|
| [01 – Cadre du SMSI](docs/01-cadre-smsi.md) | Contexte, parties intéressées, périmètre, politique, rôles, critères de risque et objectifs. |
| [02 – Déclaration d'applicabilité (extrait)](docs/02-extrait-declaration-applicabilite.md) | Neuf mesures de l'Annexe A liées aux prestataires, avec leur état, leurs responsables et la preuve attendue. |
| [03 – Revue de suivi de M1](docs/03-revue-de-suivi-M1.md) | Vérification de la preuve, action corrective, revue de direction et audit interne prévu. |
| [04 – DORA et contrat de l'opérateur](docs/04-dora-contrat-operateur.md) | La restitution des données (insolvabilité, résolution, cessation d'activité ou fin du contrat) et la mesure M14. |
| [Fiche de réception](preuves/fiche-reception-courrier-operateur.md) | Examen du courrier de l'opérateur : preuve non apportée. |
| Captures : audit ([en-tête](captures/01a-audit-en-tete.png), [clauses](captures/01b-audit-clauses.png)) | L'audit du mini-SMSI et le résultat de ses 30 clauses. |
| [Capture : clause 6.1.1](captures/02-clause-hors-perimetre.png) | Une clause non évaluée, avec son motif. |
| [Capture : clause 5.2](captures/03-clause-preuve.png) | La politique, partiellement conforme, avec sa preuve. |
| [Capture : mesures](captures/04-mesures-p3.png) | Les mesures M10 à M14 et les mesures provisoires, avec responsables et échéances. |
| Captures : [constat](captures/05a-constat.png) et [preuve rejetée](captures/05b-constat-preuve.png) | Le constat « M1 non tenue » et la fiche au statut « Rejeté ». |
| [Capture : scénarios](captures/06-scenarios-proprietaires.png) | Les 8 scénarios de risque et leurs propriétaires. |

## Ce qui est démontré

- **Cadre** : périmètre, parties intéressées, politique (rédigée, non signée) et trois objectifs mesurables.
- **Rôles et risques** : un propriétaire pour chacun des 8 scénarios. Il accepte un risque résiduel Faible ou Moyen par délégation ; un risque Élevé revient à la Direction.
- **Déclaration d'applicabilité** : 9 mesures de l'Annexe A sur les prestataires, et les mesures M10 à M14, qui complètent les mesures M1 à M9 de P2.
- **Suivi d'une mesure par la preuve** : la preuve est définie, la lettre de l'opérateur est écartée, un constat est ouvert.
- **Pilotage** : revue de direction, action corrective et trois questions préparées pour l'audit interne, indépendant du RSSI.
- **Un contrat sous DORA** : classement du tiers payant en fonction critique ou importante, écart sur la restitution des données et clause proposée.

## Méthode et sources

La démarche suit les clauses d'ISO/IEC 27001:2022 et de son amendement 1:2024. Le texte de la norme n'est pas reproduit dans les documents. L'appréciation des risques est celle de P2 (méthode EBIOS RM, matrice 4×4), sans changement.

- [Règlement (UE) 2022/2554 (DORA)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32022R2554) : art. 2 §3 b ; art. 3, points 21 et 22 ; art. 28 §8 ; art. 30 §2 d et §3 f.
- [Directive 2009/138/CE (Solvabilité II)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32009L0138), art. 4, et [directive (UE) 2025/2](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32025L0002).
- ACPR, [FAQ sur la directive et le règlement DORA](https://acpr.banque-france.fr/fr/reglementation/focus-sur-la-reglementation/transverse/digital-operational-resilience-act-dora/faq-sur-la-directive-et-le-reglement-dora).
- DREES, [données sur les organismes et les couvertures complémentaires santé](https://drees.solidarites-sante.gouv.fr/communique-de-presse-jeux-de-donnees/jeux-de-donnees/250923_DATA_organismes-couvertures-compl%C3%A9mentaires-sant%C3%A9).
- La CNIL et le RGPD sont cités comme cadre, sans document précis.

## Limites

- Le mini-SMSI est allégé : l'extrait couvre 9 des 93 mesures de l'Annexe A, la revue ne traite que l'opérateur de tiers payant et l'examen DORA une seule exigence d'un seul contrat.
- La revue du 06/04/2027 est un exercice : la lettre, les décisions et leurs suites sont simulées. L'audit interne est prévu, pas réalisé.
- Cinq clauses ne sont pas évaluées, car hors du périmètre de cet exercice pédagogique : 6.1.1 (risques et opportunités propres au SMSI non traités), 6.3 (planification des changements non traitée), 7.2 (compétences non définies), 7.4 (pas de plan de communication) et 7.5.3 (maîtrise des documents non définie). Ces exigences restent obligatoires pour un SMSI complet.
- Dans l'outil, les dates système sont celles de la saisie (10/12/2026), alors que la revue est datée du 06/04/2027.
- Les entrées de l'Annexe A de l'audit P3 pointent vers les mêmes mesures que celles de P2 : modifier l'une de ces mesures se voit dans les deux audits.
- L'outil utilisé est CISO Assistant Community v4.3.3.

## Transparence

Rédaction et relecture réalisées avec l'aide d'outils d'IA ; les choix de méthode, les évaluations et les validations sont ceux de l'auteure.

## Licence

Les documents et les captures de ce dépôt sont publiés sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr) (texte dans le fichier [LICENSE](LICENSE)). Les contenus tiers restent soumis à leurs propres conditions, notamment les intitulés du catalogue ISO/IEC 27001:2022 repris par l'outil et les mesures de référence qu'il suggère. Les descriptions des exigences du référentiel sont masquées sur les captures (droits de la norme) ; restent visibles les numéros, les intitulés, les appréciations, ainsi que les observations et les preuves de l'auteure. Cette licence n'accorde aucun droit sur les textes de la norme. CISO Assistant (licence AGPL-3.0 pour l'édition Community) n'est pas redistribué ici.

## English summary

This portfolio exercise builds a light ISO/IEC 27001:2022 ISMS, focused on service providers, for Mamori, a fictional French mutual health insurer.
It extends an EBIOS Risk Manager study: scope, policy, roles, risk owners and a supplier-focused Statement of Applicability extract.
A follow-up review dated 06/04/2027 tests one measure: the third-party payment operator sends a letter instead of the signed contract amendment, so the measure stays open.
It also covers management review, corrective action, a planned internal audit and one DORA contract requirement (return of data).
The review is a simulated exercise; the documents are in French, published under CC BY 4.0.
