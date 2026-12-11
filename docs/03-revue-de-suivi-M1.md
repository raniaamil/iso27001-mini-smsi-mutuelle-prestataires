# Revue de suivi de la mesure M1 : opérateur de tiers payant

Version 0.1 · revue simulée, datée du 06/04/2027

Cette revue est un exercice. Elle applique le cadre du SMSI (doc 01) et l'extrait de la déclaration d'applicabilité (doc 02) à un cas concret. Elle ne traite que l'opérateur de tiers payant. Les trois autres prestataires ne sont pas couverts.

**Faits de la simulation** (les seuls ajoutés à P2 et aux docs 01 et 02) :
1. M1 était due le 31/03/2027.
2. Le 29/03/2027, l'opérateur de tiers payant écrit que la mesure est en place, car ses conditions générales couvrent le sujet.
3. Ces conditions générales contiennent des clauses de sécurité générales, sans les trois clauses attendues.
4. Aucun avenant n'est signé.
5. La fiche de repli provisoire de R.04 (MP-R.04) est rédigée, mais pas testée.

## 0. En deux minutes

- **Le risque.** R.04 : un ransomware sur la plateforme de l'opérateur de tiers payant. Niveau actuel : Élevé. Il dépasse le seuil de tolérance. La Direction le tolère par écrit jusqu'au 30/06/2027.
- **La mesure choisie.** M1 : clauses de sécurité et de notification d'incident dans les contrats prestataires. Due le 31/03/2027, portée par le RSSI.
- **La preuve attendue.** Un avenant signé avec trois clauses : alerte en cas d'incident (4 h puis 24 h), déclaration des sous-traitants, droit d'audit.
- **Ce qui est reçu.** Une lettre de l'opérateur et ses conditions générales. Pas d'avenant.
- **La décision.** M1 reste ouverte et R.04 reste Élevé. La Direction escalade auprès de la direction de l'opérateur. L'avenant doit être signé avant le 30/06/2027. La stratégie de sortie est de toute façon exigée par DORA pour cette fonction (doc 04). Si l'avenant n'est pas signé au 30/06/2027, l'étude concrète d'un remplacement de l'opérateur est lancée.

## 1. Vérification de la preuve (clause 9.1)

**Qui.** Le RSSI, qui pilote M1 (doc 01, section 5).

**Quoi.** La lettre de l'opérateur du 29/03/2027 et ses conditions générales. Elles sont comparées à la preuve définie pour M1 (doc 01, section 7 ; doc 02, A.5.20).

| Clause attendue | Attendu | Reçu | Conclusion |
|---|---|---|---|
| Alerte en cas d'incident | Première alerte 4 h après la détection, même incomplète ; détails sous 24 h | Clauses de sécurité générales, sans obligation d'alerte ni délai | Absente |
| Déclaration des sous-traitants | Liste des sous-traitants déclarée par l'opérateur | Rien | Absente |
| Droit d'audit | Droit pour Mamori d'auditer l'opérateur | Rien | Absente |
| Forme de la preuve | Avenant signé par les deux parties | Lettre de l'opérateur et conditions générales | Non conforme |

Conclusion du RSSI : la preuve n'est pas apportée. Aucune des trois clauses n'est présente.

## 2. Statut de M1

**M1 reste ouverte. Son échéance du 31/03/2027 est dépassée.**

Une déclaration du prestataire n'est pas une preuve. La preuve définie est l'avenant signé. Dans CISO Assistant, M1 reste « à faire ». Un constat est ouvert, lié à M1 et à l'exigence A.5.20. La fiche de réception du courrier est enregistrée comme preuve rejetée, rattachée à A.5.20 et au constat.

## 3. Effet sur les risques

**R.04 reste Élevé.** La baisse vers Faible n'est pas acquise.

Elle ne le serait pas non plus avec le seul avenant. Dans P2, le résiduel Faible de R.04 dépend de quatre mesures (doc 02 de P2) :
- M1 (contrat) ;
- M2 (évaluation de l'opérateur) ;
- M3 (authentification forte) ;
- M8 (sauvegardes testées et plan de repli du tiers payant).

P2 précise aussi que M3 s'étend aux accès chez l'opérateur par les clauses de M1. Sans avenant, cette extension n'a pas de base.

M1 n'est pas close. Aucun résiduel des scénarios qui s'appuient sur elle ne peut donc être déclaré atteint :

| Scénario | Niveau actuel | Résiduel visé | Statut du résiduel |
|---|---|---|---|
| R.01 | Élevé | Moyen | Cible non démontrée par cette revue |
| R.02 | Moyen | Moyen | Niveau actuel égal à la cible ; effet des mesures non démontré par cette revue |
| R.04 | Élevé | Faible | Non atteint |
| R.05 | Moyen | Faible | Cible non démontrée par cette revue |
| R.07 | Élevé | Moyen | Cible non démontrée par cette revue |
| R.08 | Moyen | Faible | Cible non démontrée par cette revue |

Aucun niveau n'est modifié.

M3 était due à la même date. Elle fait l'objet d'un point distinct, non traité ici ; tant que sa preuve n'est pas contrôlée, elle n'est pas considérée comme faite.

La fiche de repli de R.04 (MP-R.04) est rédigée mais pas testée. C'est une mesure provisoire : elle ne fait baisser aucun niveau (doc 01, section 5). Son test rejoint celui du plan de repli prévu par M8 (30/06/2027).

## 4. Écart et action corrective (clause 10.2)

**L'écart.** L'objectif 1 n'est pas atteint à l'échéance du 31/03/2027. Il demande un avenant signé avec chaque prestataire, et l'opérateur de tiers payant n'en a pas.

**Réaction immédiate** (06/04/2027) :
- M1 reste « à faire » dans CISO Assistant ; son échéance du 31/03/2027 est dépassée ;
- un constat est ouvert, lié à M1 et à l'exigence A.5.20 ;
- la fiche de réception du courrier est enregistrée comme preuve rejetée, rattachée à A.5.20 et au constat ;
- la Direction est informée et réexamine sa décision de tolérance (section 5).

**Cause.** Mamori n'a de levier sur un prestataire qu'à la signature, au renouvellement ou par avenant (frein de M1 noté dans P2). La négociation de l'avenant n'a pas été anticipée. L'opérateur a donc répondu par ses conditions générales.

**Actions.**

*Corriger ce cas*

| Action | Responsable | Date |
|---|---|---|
| Courrier de la Direction de Mamori à la direction de l'opérateur : demande de signature de l'avenant aux trois clauses, qui porte aussi la clause de restitution et de sortie (M14), suivie séparément : la preuve de M1 reste les trois clauses | Direction (préparé par le RSSI) | 30/04/2027 |
| Demande d'un engagement écrit provisoire de l'opérateur : un contact d'alerte et l'engagement de prévenir Mamori en cas d'incident | RSSI | 30/04/2027 |
| Négociation et signature de l'avenant (il porte aussi la clause M14, suivie séparément) | RSSI, signature par la Direction | 30/06/2027 |
| Préparation de l'étude concrète d'un remplacement de l'opérateur (la stratégie de sortie est de toute façon exigée par DORA, doc 04), lancée si l'avenant n'est pas signé au 30/06/2027 | Responsable du service remboursements, avec le RSSI et la DSI | Lancement le 30/06/2027 si l'avenant n'est pas signé |

L'engagement écrit provisoire réduit l'attente, mais il ne vaut pas preuve de M1.

*Éviter que cela se reproduise*

| Action | Responsable | Date |
|---|---|---|
| Pour chaque mesure qui dépend d'un prestataire, envoyer une demande écrite précisant la preuve attendue et la date, au moins trois mois avant l'échéance ; tenir un calendrier des contrats (renouvellements, avenants). Pour M2, M8 et M14, dues le 30/06/2027, la demande part sans délai ; celle de M14 passe par l'avenant de M1 : une seule négociation pour M1 et M14. L'audit interne vérifie aussi que chaque demande écrite a été envoyée au moins trois mois avant l'échéance de la mesure, sauf pour M2, M8 et M14 | RSSI | 30/04/2027 |

**Comment on vérifiera que les actions ont marché.**
- Au 30/06/2027 : l'avenant reçu est contrôlé par le RSSI avec le même tableau qu'en section 1. Les trois clauses doivent être présentes.
- Au point trimestriel suivant : chaque mesure qui dépend d'un prestataire a une demande écrite datée, et le calendrier des contrats existe.
- Au 30/09/2027 : l'exercice M12 mesure si la première alerte arrive bien dans les 4 h.
- Au 3e trimestre 2027 : l'audit interne vérifie le traitement de l'écart (section 6).

## 5. Revue de direction (clause 9.3)

**Date.** 06/04/2027. C'est le point trimestriel prévu par la décision de tolérance des risques Élevés.

**Participants.** Direction, RSSI, DSI, responsable du service remboursements (propriétaire de R.04), DPO.

**Éléments d'entrée**

| Élément | À cette date |
|---|---|
| Suites des revues précédentes | Aucun à cette date (première revue) |
| Changements des enjeux internes et externes | Aucun à cette date |
| Attentes des parties intéressées | Lettre de l'opérateur du 29/03/2027 : M1 déclarée en place via ses conditions générales |
| Écarts et actions correctives | M1 non tenue (section 4) |
| Surveillance et mesure | Objectif 1 non atteint au 31/03/2027. Objectifs 2 et 3 : échéance au 30/06/2027 |
| Résultats d'audit | Aucun à cette date. Audit interne prévu au 3e trimestre 2027 |
| Risques et plan de traitement | R.04 reste Élevé, toléré jusqu'au 30/06/2027. Fiche de repli rédigée, non testée |
| Pistes d'amélioration | Anticiper la négociation des avenants avant les échéances de mesure |

**Décisions de la Direction**
1. Escalade de direction à direction auprès de l'opérateur de tiers payant.
2. L'avenant aux trois clauses doit être signé avant le 30/06/2027 (clause M14 suivie séparément).
3. La stratégie de sortie est de toute façon exigée par DORA pour cette fonction (doc 04). Si l'avenant n'est pas signé au 30/06/2027, l'étude concrète d'un remplacement de l'opérateur est lancée.
4. La tolérance de R.04 reste valable jusqu'au 30/06/2027, sans changement.
5. M1 reste ouverte. L'engagement écrit provisoire est demandé, sans valeur de preuve.
6. Pour chaque mesure qui dépend d'un prestataire, le RSSI envoie une demande écrite avec la preuve attendue et la date, au moins trois mois avant l'échéance, et tient un calendrier des contrats. Pour M2, M8 et M14, la demande part sans délai. Vérification au point trimestriel suivant.

## 6. Audit interne (clause 9.2)

La fonction d'audit interne, indépendante du RSSI, vérifiera ce cas au 3e trimestre 2027. Elle répondra à trois questions :
1. **La preuve était-elle exigée ?** La preuve de M1 était-elle définie avant l'échéance, et a-t-elle été demandée à l'opérateur ? Chaque demande écrite prévue par l'action préventive a-t-elle été envoyée au moins trois mois avant l'échéance de la mesure (sauf pour M2, M8 et M14, demande sans délai) ?
2. **Le statut était-il honnête ?** M1 est-elle restée ouverte tant que l'avenant n'était pas signé ? La lettre du 29/03/2027 a-t-elle été écartée comme preuve ?
3. **La décision a-t-elle été suivie ?** L'escalade, l'engagement provisoire et la signature avant le 30/06/2027 ont-ils eu lieu ? Sinon, l'étude d'un remplacement de l'opérateur a-t-elle démarré ?

Sources consultées : CISO Assistant (statut de M1, constat et fiche de réception), ce compte rendu, les échanges avec l'opérateur. Aucun résultat n'existe à cette date.

## 7. Prochain réexamen

**Le 30/06/2027**, le responsable du service remboursements (propriétaire de R.04) et le RSSI réexaminent les preuves de M1, M2, M3 et M8. La tolérance de R.04 prend fin à cette date : si R.04 reste Élevé, la Direction prend et consigne une nouvelle décision, que l'avenant soit signé ou non.

Pour l'avenant, deux issues :
- **Avenant signé.** Le RSSI vérifie les trois clauses. La partie opérateur de M1 est close ; M1 n'est close que lorsque les quatre prestataires ont leur avenant. M12 vérifie ensuite, au 30/09/2027, que l'alerte fonctionne.
- **Avenant non signé.** M1 a trois mois de retard. R.04 reste à son niveau actuel et le résiduel Faible n'est plus retenu comme prévision tant qu'une nouvelle date n'est pas fixée (dans l'esprit de la règle de P2 sur les retards). L'étude concrète d'un remplacement de l'opérateur démarre ; la stratégie de sortie, elle, est exigée par DORA dans tous les cas (doc 04).

**Événements qui déclenchent une revue sans attendre** (P2, doc 03) :
- un incident de sécurité ou un arrêt de service chez un prestataire, ou une attaque publique chez un prestataire de même nature ;
- l'arrivée d'un nouveau prestataire qui accède aux données des adhérents, ou le départ d'un prestataire ;
- une nouvelle obligation réglementaire qui touche Mamori ;
- un résultat négatif à un test ou à une évaluation prévus par les mesures ;
- un changement notable du périmètre de l'étude.
