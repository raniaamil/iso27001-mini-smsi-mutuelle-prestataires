# Cadre du SMSI de Mamori

Version 0.1 · décembre 2026

Mamori est une mutuelle inventée pour ce projet. Ce document pose le cadre d'un mini-SMSI ISO 27001:2022 allégé, centré sur les prestataires. Il prolonge l'étude EBIOS RM du projet P2, dont il reprend les faits et les niveaux sans les modifier. Les numéros de clause (4.1, 4.2, etc.) renvoient à la norme, dont le texte n'est pas reproduit.

Le suivi (mesures, preuves, évaluation des clauses) sera tenu dans CISO Assistant. Les documents sont en Markdown.

## 1. Contexte et enjeux (clause 4.1)

**Enjeux externes**
- Mamori est une mutuelle d'environ 210 000 adhérents et 320 salariés. Elle relève de Solvabilité II, donc de DORA, et du RGPD. Elle est contrôlée par l'ACPR et la CNIL (P2, doc 01).
- Le tiers payant est confié à un opérateur externe unique. Les attaques publiques contre des opérateurs de tiers payant, dont celle de mai 2026, montrent que l'incident d'un prestataire touche directement les adhérents (P2, doc 01).
- Les prestataires sont aussi l'hébergeur, l'éditeur du logiciel de gestion et le gestionnaire délégué des dossiers adhérents.
- **Changement climatique.** C'est un enjeu limité mais pertinent. Une canicule ou une inondation peut toucher la disponibilité de l'hébergeur et des prestataires. Il est traité par la continuité d'activité (plan de continuité existant et mesure M8 de P2), pas par un scénario de risque séparé.

**Enjeux internes**
- L'état des lieux initial de P2, mené par le RSSI (ce n'est pas un audit interne indépendant), évalue 20 mesures de l'Annexe A : 5 conformes, 13 partiellement conformes, 2 non conformes. 9 des 15 faiblesses concernent les prestataires (P2, doc 04 et 05).
- Huit scénarios de risque : 4 au niveau Élevé aujourd'hui, 4 au niveau Moyen. Neuf mesures additionnelles (M1 à M9) sont planifiées du 31/03/2027 au 30/09/2027 (P2, doc 02 et 03).

## 2. Parties intéressées et leurs attentes (clause 4.2)

| Partie intéressée | Attente principale | Source P2 |
|---|---|---|
| Direction | Décider sur les risques élevés, les moyens et le calendrier | doc 04 |
| Adhérents | Données de santé protégées, remboursements justes et à temps | doc 01 (événements redoutés) |
| Professionnels de santé | Tiers payant disponible, paiements reçus | doc 01, doc 02 (R.04) |
| Opérateur de tiers payant, hébergeur, éditeur, gestionnaire délégué | Exigences claires dans le contrat ; prévenir en cas d'incident | doc 01, doc 03 (M1, M2) |
| CNIL et ACPR | Notification dans les délais après un incident | doc 02 (R.08), doc 03 (M9) |
| Service remboursements | Mesures applicables sans bloquer le travail | doc 03 (freins M3, M6) |
| DSI, RSSI, DPO | Rôles et responsabilités clairs | doc 01 (RACI) |

Le SMSI prend en compte l'ensemble de ces attentes.

## 3. Périmètre (clause 4.3)

**Dans le périmètre**
- La gestion des adhérents, les remboursements et le tiers payant.
- Les relations avec les prestataires de ce périmètre : opérateur de tiers payant et portail de prise en charge, hébergeur, éditeur du logiciel de gestion, gestionnaire délégué (dont la numérisation du courrier et des pièces).
- Les équipes internes qui agissent sur ce périmètre : service remboursements, DSI, RSSI, DPO, Direction.

**Interfaces**
- Le portail de prise en charge entre l'opérateur et les professionnels de santé.
- Les accès des prestataires aux données des adhérents.
- Les échanges avec la CNIL et l'ACPR.

**Exclu** : les placements financiers, le réseau de soins propre et les fonctions support internes qui n'agissent pas sur ce périmètre. Motif : ces activités ne participent ni aux remboursements, ni au tiers payant, ni aux relations avec les prestataires concernés.

## 4. Politique de sécurité de l'information (clause 5.2)

*Approuvée par la Direction : non signée à ce jour. Revue chaque année, avec les objectifs de la section 7.*

Mamori protège les données de santé et les données personnelles de ses adhérents, et garantit des remboursements et un tiers payant fiables. Pour cela, la Direction s'engage à :

1. Gérer les risques avec la méthode EBIOS RM. Le seuil de tolérance est Moyen : un risque Élevé n'est pas accepté en l'état.
2. Exiger de chaque prestataire du périmètre un avenant signé comprenant trois clauses : alerte en cas d'incident, déclaration des sous-traitants, droit d'audit (pour l'opérateur de tiers payant, le même avenant porte aussi la clause de restitution des données et de sortie, mesure M14).
3. Évaluer la sécurité de chaque prestataire avant le contrat, puis chaque année.
4. Tester la continuité du tiers payant et les sauvegardes, qualifier chaque incident et notifier la ou les autorités compétentes lorsque les critères de notification sont réunis.
5. Donner à chaque risque un propriétaire, qui accepte ou non le risque résiduel selon les règles ci-dessous.
6. Faire auditer le dispositif par la fonction d'audit interne, indépendante du RSSI.
7. Mettre à disposition les moyens nécessaires et corriger les écarts constatés.
8. Respecter les obligations légales, réglementaires et contractuelles.
9. Améliorer le SMSI en continu.

Les objectifs de la section 7 découlent de cette politique. Le personnel et les prestataires concernés l'appliquent : elle leur est communiquée, et elle est disponible pour les autres parties intéressées. Le RSSI la fait vivre.

## 5. Rôles et responsabilités (clause 5.3)

| Rôle | Responsabilités dans le SMSI |
|---|---|
| Direction | Approuve la politique et les objectifs ; donne les moyens ; tranche sur tout risque Élevé ; porte la mesure M6 |
| RSSI | Tient le registre des risques et le suivi des mesures ; pilote M1, M2, M9, M12 à M14 ; rend compte à la Direction |
| DPO | Conseille sur le RGPD et les violations de données ; contrôle ; n'est pas propriétaire de risque |
| DSI | Porte les mesures techniques (M3, M4, M5, M7, M8), M10 et MP-R.01 ; propriétaire des risques liés aux prestataires informatiques |
| Responsable du service remboursements | Propriétaire des risques de l'activité remboursements et tiers payant ; porte MP-R.03, MP-R.04 et MP-R.07 |
| Fonction de vérification de la conformité (fonction clé Solvabilité II) | Assure la veille réglementaire (RGPD, DORA, textes applicables) et remet une note trimestrielle à la Direction (mesure M11) |
| Audit interne (fonction clé Solvabilité II) | Évalue le SMSI de façon indépendante du RSSI ; rend compte à la Direction |

Le propriétaire de risque approuve le plan de traitement de ses risques et accepte ou refuse le risque résiduel.

**Évolution du RACI de P2.** P2 donne à la Direction le rôle A/R pour « Acceptation du risque résiduel », avec le RSSI, le DPO et la DSI consultés et le service remboursements informé (doc 01). P3 remplace cette ligne :
- **Risque résiduel Faible ou Moyen** : le propriétaire de risque (A/R) l'accepte, par délégation de la Direction. La Direction est informée.
- **Risque Élevé** : il dépasse le seuil de tolérance. La Direction (A/R) tranche.
- Le RSSI et le DPO restent consultés.

### Propriétaires de risque

Règle : risque de l'activité remboursements et tiers payant = responsable du service remboursements ; risque lié à un prestataire informatique (éditeur, hébergeur) = DSI ; obligation réglementaire = Direction. Ni le RSSI ni le DPO ne sont propriétaires.

| ID | Scénario | Actuel → résiduel | Propriétaire | Pourquoi ce propriétaire |
|---|---|---|---|---|
| R.01 | Accès aux dossiers adhérents détourné via le gestionnaire délégué | Élevé → Moyen | Responsable du service remboursements | Le risque touche les dossiers adhérents que le service utilise au quotidien. |
| R.02 | Mise à jour ou maintenance piégée via l'éditeur du logiciel de gestion | Moyen → Moyen | DSI | L'éditeur est un prestataire informatique : la DSI gère la relation et les mises à jour. |
| R.03 | Extraction en masse avec des comptes de professionnels de santé compromis | Élevé → Moyen | Responsable du service remboursements | Ces comptes servent au portail de prise en charge, activité du service. |
| R.04 | Ransomware sur la plateforme de l'opérateur de tiers payant | Élevé → Faible | Responsable du service remboursements | L'impact porte sur le tiers payant, activité du service ; l'activité prime sur la nature informatique de la plateforme. |
| R.05 | Ransomware sur l'infrastructure de l'hébergeur | Moyen → Faible | DSI | L'hébergeur est un prestataire informatique géré par la DSI. |
| R.06 | Fausses demandes de remboursement via des comptes de professionnels de santé compromis | Moyen → Faible | Responsable du service remboursements | Les fausses demandes frappent directement les remboursements. |
| R.07 | Modification de coordonnées bancaires via le gestionnaire délégué | Élevé → Moyen | Responsable du service remboursements | Le risque touche les remboursements et prélèvements. Il peut différer du responsable de la mesure M6, portée par la Direction. |
| R.08 | Notification tardive ou incomplète à la CNIL ou à l'ACPR | Moyen → Faible | Direction | Obligation réglementaire : la Direction en répond. |

Les acceptations à faire sont celles des résiduels Moyen de R.01, R.02, R.03 et R.07. Aucun résiduel n'est Élevé. P2 les laisse « à valider par la Direction » et ne les enregistre pas dans l'outil.

Les résiduels Faibles (R.04, R.05, R.06 et R.08) sont validés en bloc par leur propriétaire, par délégation de la Direction (pour R.08, la Direction est elle-même propriétaire). Cette validation est consignée avec la décision de traitement du risque.

### Risques Élevés en attendant les mesures

R.01, R.03, R.04 et R.07 sont au niveau Élevé : ils dépassent le seuil de tolérance. La Direction les tolère par écrit jusqu'au 30/06/2027 (non signée à ce jour), avec un point chaque trimestre. Si une échéance glisse, elle réexamine sa décision.

Chaque risque reçoit une mesure provisoire, avec une échéance au 30/04/2027. Ces mesures ne font baisser aucun niveau.

| ID | Mesure provisoire | Responsable |
|---|---|---|
| MP-R.01 | Revue immédiate des comptes du gestionnaire délégué et fermeture des comptes inutiles | DSI |
| MP-R.03 | Demander à l'opérateur de tiers payant un relevé hebdomadaire des comptes de professionnels de santé aux consultations anormales, et les suspendre en cas de doute | Responsable du service remboursements |
| MP-R.04 | Rédiger une fiche de repli : contacts d'urgence et traitement manuel des prises en charge | Responsable du service remboursements |
| MP-R.07 | Avant tout changement de coordonnées bancaires, rappeler l'adhérent sur un numéro déjà connu | Responsable du service remboursements |

## 6. Critères de risque et d'acceptation (clause 6.1.2)

Repris de P2 (doc 02), sans changement.

- **Matrice 4×4** : gravité (Mineur, Significatif, Important, Critique) croisée avec la vraisemblance (Peu vraisemblable, Vraisemblable, Très vraisemblable, Certain).
- **Niveaux** : Faible (acceptable en l'état), Moyen (tolérable sous contrôle, avec suivi et actions d'amélioration), Élevé (inacceptable, réduction à court terme).
- **Seuil de tolérance : Moyen.** Un scénario est tolérable si son niveau est Faible ou Moyen.
- **Traitement** : Atténuer pour les huit scénarios. Pas de risque inhérent : le niveau actuel tient compte des mesures existantes, le niveau résiduel des mesures additionnelles réalisées.
- **Règle de lecture** : un résiduel n'est atteint que si ses mesures sont faites. Une mesure en retard de plus de trois mois fait relire le risque à son niveau actuel, et la Direction est informée (P2, doc 03).
- **Acceptation** : voir les règles de la section 5.

**Grille complète** (matrice 4×4 de CISO Assistant utilisée par P2). Chaque case donne le niveau de risque.

| Vraisemblance \ Gravité | Mineur | Significatif | Important | Critique |
|---|---|---|---|---|
| Certain | Moyen | Élevé | Élevé | Élevé |
| Très vraisemblable | Moyen | Moyen | Élevé | Élevé |
| Vraisemblable | Faible | Faible | Moyen | Moyen |
| Peu vraisemblable | Faible | Faible | Faible | Moyen |

## 7. Objectifs de sécurité mesurables (clause 6.2)

| Objectif | Indicateur et cible | Échéance | Responsable | Source P2 |
|---|---|---|---|---|
| 1. Encadrer les prestataires par contrat | 4 prestataires sur 4 liés à Mamori par un avenant signé avec les trois clauses (M1) | 31/03/2027 | RSSI | doc 03 : indicateur « contrats avec clauses de notification », 4 sur 4 |
| 2. Évaluer les prestataires | 4 prestataires sur 4 évalués depuis moins de 12 mois (M2) | 30/06/2027 | RSSI | doc 03 : indicateur « prestataires évalués », 4 sur 4 |
| 3. Garantir la continuité du tiers payant | Dernier test de restauration et de repli avec l'opérateur datant de moins de 12 mois (M8) | 30/06/2027 | DSI | doc 03 : indicateur « date du dernier test », moins de 12 mois |

Le suivi se fait dans CISO Assistant, mesure par mesure, avec la preuve rattachée. Pour M1, la preuve est l'avenant signé.
