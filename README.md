# NovaBank | Gouvernance et risques cyber

**Projet académique GRC** · ISO/IEC 27001 · ISO/IEC 27002

NovaBank est un cas d’étude bancaire fictif. L’objectif : partir des processus métier et des informations à protéger pour proposer des mesures de sécurité, puis expliquer comment vérifier qu’elles fonctionnent. Ce projet étudie un système de management de la sécurité de l’information (SMSI) ; il ne s’agit ni d’un audit réel ni d’une certification.

## Démarche du projet

1. **Cartographier les processus et les actifs.** Distinguer les actifs métier, comme les données et les opérations, des actifs qui les supportent, comme les applications, les identités et l’infrastructure.
2. **Analyser les risques.** Décrire un scénario, ses conséquences et les contrôles déjà en place, puis estimer l’impact et la vraisemblance pour prioriser le traitement.
3. **Proposer et suivre les mesures.** Pour chaque risque prioritaire, définir une action, un responsable, une échéance et un élément de preuve à examiner avant de clôturer l’action.

ISO/IEC 27001 sert de cadre pour le SMSI et la gestion des risques. ISO/IEC 27002 guide le choix et la mise en œuvre des mesures de sécurité. Le choix d’une mesure dépend du risque identifié ; la présence d’une procédure ne suffit pas à démontrer que le contrôle fonctionne.

## Exemple de registre des risques

*Scénarios, actifs, scores et actions fictifs, ajoutés pour illustrer la démarche. Ils ne décrivent aucun système réel.*

| ID | Actif métier → actif support | Scénario et conséquence | V × I | Traitement proposé | Responsable proposé |
| --- | --- | --- | ---: | --- | --- |
| R01 | Dossiers clients → annuaire et application de gestion | Un compte reste actif après un départ, permettant un accès non autorisé à des données clients. | 3 × 3 = 9 | Rapprocher les départs et comptes actifs, retirer les droits et revoir les exceptions. | Équipe gestion des accès |
| R02 | Opérations de paiement → plateforme et sauvegardes | Une indisponibilité prolongée empêche le traitement des opérations. | 2 × 3 = 6 | Définir les objectifs de rétablissement avec le métier et tester la restauration. | Équipe exploitation |
| R03 | Relevés clients → espace de partage | Un partage trop large rend un relevé accessible à un destinataire non habilité. | 2 × 2 = 4 | Restreindre les groupes de partage et revoir les partages externes. | Responsable applicatif |

**Échelle de l’exemple :** vraisemblance (V) et impact (I), chacun de 1 à 3. Priorités proposées : 1–2 faible, 3–4 modérée, 6–9 élevée. Les scores illustrent la méthode ; ils ne sont pas des mesures observées.

## Exemple détaillé : contrôler les comptes après un départ

**Décision.** Prioriser R01 : un accès qui reste actif après un départ risque d’exposer des données clients. Lancer un rapprochement entre la liste des départs et un export des comptes actifs, puis faire valider les exceptions par le propriétaire de l’application.

| Étape | Action proposée | Preuve attendue |
| --- | --- | --- |
| J+5 | Recenser les comptes encore actifs et qualifier les exceptions. | Export daté et tableau de rapprochement, consultables par les personnes autorisées. |
| J+10 | Désactiver les comptes non justifiés ou retirer les droits concernés. | Tickets de correction et nouvel export de l’application. |
| J+15 | Refaire le contrôle et traiter les écarts restants. | Résultat du second contrôle et validation du responsable. |

**Indicateur proposé :** part des comptes concernés dont les droits ont été retirés dans le délai fixé. Mesurer aussi le nombre d’exceptions encore ouvertes, leur ancienneté et leur date de revue. Un ticket « fermé » n’est pas à lui seul une preuve : le nouvel export doit confirmer le retrait des droits. Le risque résiduel serait réévalué après le second contrôle.

## Périmètre de publication

Cette synthèse de portfolio ne contient ni données personnelles, ni documentation d’entreprise, ni résultats de contrôle réels.
