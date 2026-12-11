# Extrait de la déclaration d'applicabilité

Version 0.1 · décembre 2026

Ce document est un extrait de la déclaration d'applicabilité (clause 6.1.3 d), centré sur les prestataires. Il traite 9 mesures de l'Annexe A de la norme ISO/IEC 27001:2022. Les 84 autres mesures de l'Annexe A ne sont pas exclues : elles ne sont pas couvertes par cet extrait. Une déclaration complète traite les 93 mesures, y compris les mesures techniques du plan de P2.

Les états viennent de l'état des lieux initial de P2 (doc 05 de P2 et export de son audit). Les mesures E1 à E12 sont les mesures existantes de P2, M1 à M9 ses mesures additionnelles. M10 à M14 sont les mesures ajoutées par P3. Le texte de la norme n'est pas reproduit.

## Synthèse

| Réf. | Intitulé court | Applicable | État aujourd'hui (P2) | Mesures | Responsable | Échéance |
|---|---|---|---|---|---|---|
| A.5.19 | Relations avec les fournisseurs | Oui | Partiellement conforme | E3, M1, M2 | RSSI | 31/03/2027 (M1) ; 30/06/2027 (M2) |
| A.5.20 | Accords avec les fournisseurs | Oui | Partiellement conforme | E4, M1, M14 | RSSI | 31/03/2027 (M1) ; 30/06/2027 (M14) |
| A.5.21 | Chaîne d'approvisionnement TIC | Oui | Non conforme | M1, M2, M7 | RSSI ; DSI pour M7 | 31/03/2027 (M1) ; 30/06/2027 (M2) ; 30/09/2027 (M7) |
| A.5.22 | Suivi des services fournisseurs | Oui | Non conforme | M2 | RSSI | 30/06/2027 |
| A.5.23 | Services en nuage | Oui | Partiellement conforme | E5, M2 | RSSI | 30/06/2027 |
| A.5.9 | Inventaire des actifs | Oui | Partiellement conforme | M10 | DSI | 30/06/2027 |
| A.5.26 | Réponse aux incidents | Oui | Partiellement conforme | E6, M12 | RSSI | 30/09/2027 |
| A.5.31 | Exigences légales et contractuelles | Oui | Partiellement conforme | M11 | Fonction de vérification de la conformité | 31/03/2027 |
| A.6.3 | Sensibilisation et formation | Oui | Partiellement conforme | E11, M13 | RSSI | 30/09/2027 |

## Justification et preuve attendue

| Réf. | Pourquoi elle est retenue | État constaté par P2 | Preuve attendue |
|---|---|---|---|
| A.5.19 | Les scénarios R.01, R.02, R.04, R.05, R.07 et R.08 passent par un prestataire. | Vérifications à la signature du contrat, sans suivi régulier ni exigences adaptées au niveau de risque de chaque prestataire. | Avenant signé par chaque prestataire (M1) ; évaluation de sécurité datée, avec niveau de risque du prestataire, pour 4 prestataires sur 4 (M2). |
| A.5.20 | Même périmètre de scénarios. Faiblesse constatée sur le contenu des contrats. | Clauses de sécurité générales, mais pas d'obligation de prévenir la mutuelle en cas d'incident, ni de droit d'audit. | Avenant signé avec trois clauses : alerte (première alerte 4 h après la détection, même incomplète ; détails sous 24 h), déclaration des sous-traitants, droit d'audit. Clause de restitution et de sortie (M14, doc 04), suivie séparément. |
| A.5.21 | Faiblesse constatée, non conforme. Elle touche R.01, R.02, R.04, R.05, R.07 et R.08, dont R.02 par l'éditeur. | Sous-traitants des prestataires ni identifiés ni suivis. | Liste des sous-traitants déclarés par chaque prestataire, annexée à l'avenant (M1) ; procédure écrite de validation des mises à jour de l'éditeur, avec une validation datée (M7). |
| A.5.22 | Faiblesse constatée, non conforme. Un suivi régulier est la condition pour que les évaluations restent à jour. | Aucune revue régulière des prestataires (niveau de service, incidents, changements). | Évaluation de moins de 12 mois pour chaque prestataire et compte rendu de la revue annuelle (objectif 2). |
| A.5.23 | L'hébergeur et le logiciel de gestion en SaaS sont des services cloud (R.05 pour l'hébergeur ; R.01, R.02 et R.03 pour les données chiffrées, E5). | Données hébergées chiffrées (E5), mais hébergeur non évalué par la mutuelle. P2 ne distingue pas l'éditeur SaaS. | Évaluation de sécurité datée de l'hébergeur et de l'éditeur SaaS, avec la grille de M2. |
| A.5.9 | Faiblesse constatée. La mutuelle ne sait pas quelles données elle confie à quels prestataires (voir aussi A.5.21). | Inventaire des biens internes, sans les prestataires ni les données qui leur sont confiées. | Inventaire daté et validé par la DSI, listant les 4 prestataires et les données confiées à chacun. |
| A.5.26 | R.04 : un incident chez l'opérateur de tiers payant est un des cas les plus probables (très vraisemblable, Élevé). | Rôles définis, mais exercices rares et coordination avec les prestataires non testée. | Compte rendu daté d'un exercice avec l'opérateur, mesurant le délai de première alerte (4 h) et listant les actions correctrices. |
| A.5.31 | Obligation : RGPD, DORA, contrôle de l'ACPR et de la CNIL ; R.08. | Veille informelle sur les textes (RGPD, DORA), sans responsable désigné. | Désignation écrite de la fonction de vérification de la conformité et première note trimestrielle remise. |
| A.6.3 | R.01, R.03, R.06 et R.07 : l'hameçonnage compte dans ces scénarios (E11). | Formation annuelle, sans test des acquis. | Résultats du test des acquis après la formation annuelle, avec les actions décidées pour les écarts. |

## Mesures M10 à M13 ajoutées par P3

Ces quatre mesures traitent les faiblesses que le plan de P2 laisse sans mesure additionnelle. P2 les renvoie à P3. M14 est décrite dans le doc 04.

| ID | Mesure | Exigence | Responsable | Échéance |
|---|---|---|---|---|
| M10 | Ajouter à l'inventaire les prestataires et les données qui leur sont confiées | A.5.9 | DSI | 30/06/2027 |
| M11 | Confier la veille réglementaire à la fonction de vérification de la conformité, avec une note trimestrielle | A.5.31 | Fonction de vérification de la conformité | 31/03/2027 |
| M12 | Exercice d'incident avec l'opérateur de tiers payant, qui teste aussi l'alerte de 4 h prévue à l'avenant | A.5.26 | RSSI | 30/09/2027 |
| M13 | Test des acquis après la formation annuelle | A.6.3 | RSSI | 30/09/2027 |

M1 est prouvée par l'avenant signé. M12 vérifie ensuite que l'alerte fonctionne en pratique.
