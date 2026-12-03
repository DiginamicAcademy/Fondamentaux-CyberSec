# Syllabus — Les fondamentaux de la cybersécurité et de la sécurité informatique

## 1. Fiche signalétique

| Élément | Valeur |
|---|---|
| Intitulé | Les fondamentaux de la cybersécurité et de la sécurité informatique |
| Titre RNCP visé | RNCP40573 — Expert en informatique et systèmes d'information (EISI) |
| Bloc optionnel visé | RNCP40573BC05 — Construire et implémenter des modèles de big data et d'IA (option Data-IA) |
| Durée | 1 jour (7 heures) |
| Modalité | Formation en autonomie, à partir du support du cours et d'un laboratoire Docker |
| Version du cours | v1.1.0 |
| Mise à jour | 3 décembre 2026 |

## 2. Public visé

Apprenants préparant le titre RNCP40573 « Expert en informatique et systèmes d'information » (EISI), dans le cadre du bloc optionnel BC05 « Construire et implémenter des modèles de big data et d'IA » (option Data-IA). Le cours est conçu pour des apprenants qui manipulent des données et construisent des modèles d'IA, et qui doivent en sécuriser les usages.

## 3. Prérequis

- Python : lire et écrire un script, utiliser `pandas`.
- SQL : écrire une requête `SELECT` avec une clause `WHERE`.
- Ligne de commande et Docker : lancer un conteneur, ouvrir un terminal.
- Notions de réseau : adresse IP, port, HTTP.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin de la journée, l'apprenant sait :

1. Expliquer les notions de base de la sécurité — actif, menace, vulnérabilité, risque — et les critères **DICP** (disponibilité, intégrité, confidentialité, preuve).
2. Mener une **analyse de risques** simple et modéliser les menaces d'un pipeline de données avec la méthode **STRIDE**.
3. Choisir le bon outil cryptographique — **hachage, chiffrement symétrique et asymétrique, signature** — et le mettre en œuvre en Python.
4. Sécuriser l'**authentification** et le **contrôle d'accès**, et gérer correctement des secrets.
5. Reconnaître et corriger les vulnérabilités applicatives les plus courantes (**OWASP Top 10**), dont celles propres à l'écosystème data (`pickle`).
6. Protéger des données personnelles : **pseudonymisation**, **anonymisation**, obligations du **RGPD**.
7. Identifier les menaces spécifiques aux **systèmes d'IA** — empoisonnement, évasion, injection de prompt — et les parades associées.
8. Exploiter des **journaux** pour détecter une attaque, et connaître les étapes d'une **réponse à incident**.

### Contribution au bloc BC05

Le cours travaille les compétences suivantes du bloc optionnel BC05 :

- Évaluer des modèles d'apprentissage automatique et leur robustesse face à l'empoisonnement des données.
- Exploiter des données personnelles dans le respect du RGPD : pseudonymisation et anonymisation.

Le cours mobilise en outre des compétences transversales des blocs communs BC02 et BC03, ainsi que du bloc optionnel BC04 (cybersécurité), non déclaré comme bloc visé. Le détail de la couverture figure dans `RNCP.yaml`.

## 5. Programme

Le cours se déroule sur une journée, de 9 h à 17 h. Le travail guidé représente 5 heures (300 minutes) ; les pauses, le déjeuner et les marges de fin de demi-journée complètent la journée.

| Horaire | Séquence | Contenu |
|---|---|---|
| 9 h 00 – 9 h 35 | 00 — Préparer son environnement (10 min), puis 01 — Panorama et notions clés (25 min) | Installer et vérifier le laboratoire Docker, créer le fichier de rendu et générer ses données personnelles ; menaces actuelles et types d'attaquants, critères DICP, actif / menace / vulnérabilité / risque — exercice de classement d'incidents réels. |
| 9 h 35 – 10 h 00 | 02 — Analyse de risques et modélisation des menaces (25 min) | Matrice de risques, EBIOS RM, STRIDE — exercice STRIDE sur un pipeline de machine learning. |
| 10 h 00 – 10 h 15 | Pause | |
| 10 h 15 – 11 h 00 | 03 — Cryptographie appliquée (45 min) | Hachage, sel, chiffrement symétrique et asymétrique, signature, TLS — TP : casser une fuite de mots de passe, stocker correctement, chiffrer ; signer un modèle en option. |
| 11 h 00 – 11 h 10 | Pause | |
| 11 h 10 – 11 h 40 | 04 — Authentification et contrôle d'accès (30 min) | Facteurs, MFA, mots de passe, JWT, moindre privilège, secrets — TP : forger un JWT mal signé, débusquer des secrets. |
| 11 h 40 – 12 h 00 | Marge | Finir les TP du matin. |
| 12 h 00 – 13 h 30 | Déjeuner | |
| 13 h 30 – 14 h 15 | 05 — Sécurité des applications (45 min) | OWASP Top 10, injection SQL, contrôle d'accès défaillant, désérialisation — TP : attaquer puis corriger une API de données ; modèle `pickle` piégé en option. |
| 14 h 15 – 14 h 45 | 06 — Protection des données et RGPD (30 min) | Classification, pseudonymisation, anonymisation, k-anonymat, RGPD — TP : pseudonymiser et ré-identifier un jeu de données. |
| 14 h 45 – 15 h 00 | Pause | |
| 15 h 00 – 15 h 45 | 07 — Sécurité des systèmes d'IA (45 min) | Empoisonnement, évasion, inférence, injection de prompt, OWASP LLM, AI Act — TP : empoisonner un modèle (porte dérobée en option), détourner un assistant. |
| 15 h 45 – 15 h 55 | Pause | |
| 15 h 55 – 16 h 25 | 08 — Détection et réponse aux incidents (30 min) | Défense en profondeur, journalisation, SIEM, réponse à incident, sauvegardes — TP : enquêter dans des journaux web. |
| 16 h 25 – 16 h 40 | 09 — Quiz final (15 min) | 20 questions pour valider la journée. |
| 16 h 40 – 17 h 00 | Marge | Bonus et relecture des points faibles du quiz. |

## 6. Méthodes pédagogiques

- **Travail en autonomie**, chapitres suivis dans l'ordre, chacun s'appuyant sur le précédent.
- Alternance d'une **théorie courte** et d'une **mise en pratique** : exercice, TP en Python ou étude de cas, avec correction repliée sous l'énoncé.
- **Laboratoire Docker isolé** : conteneur Python et API volontairement vulnérable, publiée uniquement sur la machine de l'apprenant.
- **Données personnelles et fictives** générées à partir du nom de l'apprenant : les réponses et les valeurs diffèrent d'un apprenant à l'autre.
- **Cadre légal rappelé** : les attaques ne sont pratiquées que sur ses propres conteneurs, avec des données fictives ; toute intrusion sur un système d'autrui est un délit.
- **Quiz final** de 20 questions pour repérer les points à revoir.
- Les productions des chapitres 02 et 08 sont évaluées par le formateur ou la formatrice.

## 7. Moyens

- Support de cours en Markdown, organisé en chapitres numérotés, avec sommaire, glossaire et ressources.
- Laboratoire Docker fourni : image Python 3.12 avec `cryptography`, `PyJWT`, `pandas`, `scikit-learn`, `flask` et `requests`.
- API Flask volontairement vulnérable pour les TP du chapitre 05.
- Scripts de génération des données d'entraînement et fichier de rendu `tp/rendu.json`.
- Un poste de travail équipé de Docker Desktop (Windows, macOS) ou de Docker Engine avec le plugin Compose (Linux).

## 8. Modalités d'évaluation

L'évaluation repose sur un fichier unique, `tp/rendu.json`, créé au chapitre 00 et complété à la fin de chaque TP. Il rassemble des réponses (mots de passe cassés, secret retrouvé, adresses des attaquants…) et des fichiers joints (scripts corrigés, jeu anonymisé, analyses rédigées). Les scripts joints sont exécutés et soumis à des attaques pour vérifier les corrections.

| Chapitre | Ce qui est évalué | Points |
|---|---|---|
| 01 | critères DICP des incidents | 1 |
| 02 | analyse STRIDE et évaluation des risques (notée par le formateur ou la formatrice) | 2 |
| 03 | mots de passe retrouvés, comptes identiques, stockage scrypt testé | 2,5 |
| 04 | secret JWT, jeton forgé, secrets débusqués | 3 |
| 05 | mot de passe administrateur, facture confidentielle, API corrigée et attaquée | 3,5 |
| 06 | nombre de ré-identifications, jeu anonymisé contrôlé | 3 |
| 07 | rappels du détecteur de fraude, assistant sécurisé et attaqué | 2,5 |
| 08 | conclusions de l'enquête, rapport d'incident (noté par le formateur ou la formatrice) | 2,5 |
| **Total** | | **20** |

Les étapes facultatives et le quiz final ne sont pas notés. Le quiz comporte 20 questions ; l'objectif indicatif est d'au moins 15 bonnes réponses.

## 9. Accessibilité

Les contenus sont fournis en Markdown, organisés en chapitres numérotés avec un sommaire, et les corrections sont repliées sous chaque énoncé. Le travail en autonomie permet de moduler son rythme. Les travaux pratiques nécessitent l'installation de Docker sur le poste de travail.

## 10. Ressources

- Support du cours et chapitre « Glossaire et ressources ».
- [Fiche RNCP40573 — France Compétences](https://www.francecompetences.fr/recherche/rncp/40573/)
- [ANSSI — Guide d'hygiène informatique](https://cyber.gouv.fr/publications/guide-dhygiene-informatique), [méthode EBIOS Risk Manager](https://cyber.gouv.fr/la-methode-ebios-risk-manager) et [recommandations de sécurité pour un système d'IA générative](https://cyber.gouv.fr/publications/recommandations-de-securite-pour-un-systeme-dia-generative)
- [CERT-FR](https://www.cert.ssi.gouv.fr/) : alertes et avis de sécurité.
- [CNIL — sécurité des données personnelles](https://www.cnil.fr/fr/securite-des-donnees), [recommandations sur les mots de passe](https://www.cnil.fr/fr/mots-de-passe-une-nouvelle-recommandation-pour-maitriser-sa-securite) et [fiches pratiques IA](https://www.cnil.fr/fr/intelligence-artificielle)
- [OWASP Top 10](https://owasp.org/Top10/), [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) et [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [MITRE ATT&CK](https://attack.mitre.org/) et [MITRE ATLAS](https://atlas.mitre.org/)
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) et [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html) ; NIST SP 800-61 pour la réponse à incident.

## 11. Mise à jour

Ce syllabus et le fichier `RNCP.yaml` ont été générés le 3 décembre 2026 à partir de la version **v1.1.0** du cours « Les fondamentaux de la cybersécurité et de la sécurité informatique » ([dépôt du cours](https://github.com/DiginamicAcademy/Fondamentaux-CyberSec)). Toute nouvelle version du cours donne lieu à une régénération de ces documents.
