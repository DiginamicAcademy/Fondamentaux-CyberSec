# Syllabus : Les fondamentaux de la cybersécurité et de la sécurité informatique

## 1. Fiche signalétique

| Élément | Valeur |
|---|---|
| Intitulé | Les fondamentaux de la cybersécurité et de la sécurité informatique |
| Titre RNCP visé | RNCP40573, Expert en informatique et systèmes d'information (EISI), niveau 7, délivré par 3W ACADEMY |
| Bloc optionnel visé | RNCP40573BC05, (Option) Construire et implémenter des modèles de big data et d'IA |
| Durée | 1 jour (7 heures) |
| Mode de déroulement | Formation pouvant se dérouler en présentiel, en distanciel ou en mode mixte |
| Encadrement | Formation animée par un formateur ou une formatrice, qui peut intervenir en présentiel ou à distance |

## 2. Public visé

Apprenants préparant le titre RNCP40573 "Expert en informatique et systèmes d'information" (EISI), niveau 7, dans le cadre du bloc optionnel BC05 "(Option) Construire et implémenter des modèles de big data et d'IA" (option Data-IA). Le module s'adresse à des personnes qui manipulent des données et construisent des modèles d'IA, et qui doivent en sécuriser les usages.

## 3. Prérequis

- Python : lire et écrire un script, utiliser `pandas`.
- SQL : écrire une requête `SELECT` avec une clause `WHERE`.
- Ligne de commande et Docker : lancer un conteneur, ouvrir un terminal.
- Notions de réseau : adresse IP, port, HTTP.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin de la journée, l'apprenant sait :

1. Expliquer les notions de base de la sécurité (actif, menace, vulnérabilité, risque) et les critères **DICP** (disponibilité, intégrité, confidentialité, preuve).
2. Mener une **analyse de risques** simple et modéliser les menaces d'un pipeline de données avec la méthode **STRIDE**.
3. Choisir le bon outil cryptographique (**hachage, chiffrement symétrique et asymétrique, signature**) et le mettre en œuvre en Python.
4. Sécuriser l'**authentification** et le **contrôle d'accès**, et gérer correctement des secrets.
5. Reconnaître et corriger les vulnérabilités applicatives les plus courantes (**OWASP Top 10**), dont celles propres à l'écosystème data (`pickle`).
6. Protéger des données personnelles : **pseudonymisation**, **anonymisation**, obligations du **RGPD**.
7. Identifier les menaces spécifiques aux **systèmes d'IA** (empoisonnement, évasion, injection de prompt) et les parades associées.
8. Exploiter des **journaux** pour détecter une attaque, et connaître les étapes d'une **réponse à incident**.

### Contribution au bloc BC05

Le cours travaille les compétences suivantes du bloc optionnel BC05 "(Option) Construire et implémenter des modèles de big data et d'IA" :

- Évaluer des modèles d'apprentissage automatique et leur robustesse face à l'empoisonnement des données.
- Exploiter des données personnelles dans le respect du RGPD : pseudonymisation et anonymisation.

Le cours mobilise en outre des compétences transversales des blocs communs BC02 "Piloter des projets informatiques" et BC03 "Concevoir et développer une application informatique", ainsi que du bloc optionnel BC04 "(Option) Manager la cybersécurité des systèmes, applications et bases de données", non déclaré comme bloc visé.

## 5. Programme

Le cours se déroule sur une journée, de 9 h 00 à 12 h 30 et de 13 h 30 à 17 h 00, avec une pause déjeuner de 12 h 30 à 13 h 30. Le travail guidé représente 5 heures (300 minutes) ; les pauses et les marges complètent la journée.

| Horaire | Séquence | Contenu |
|---|---|---|
| 9 h 00 - 9 h 10 | 00. Préparer son environnement (10 min) | Installer et vérifier le laboratoire Docker, créer le fichier de rendu et les données personnelles associées. |
| 9 h 10 - 9 h 35 | 01. Panorama et notions clés (25 min) | Menaces actuelles et types d'attaquants, critères DICP, actif, menace, vulnérabilité et risque ; exercice de classement d'incidents réels. |
| 9 h 35 - 10 h 00 | 02. Analyse de risques et modélisation des menaces (25 min) | Matrice de risques, EBIOS RM, STRIDE ; exercice STRIDE sur un pipeline de machine learning. |
| 10 h 00 - 10 h 15 | Pause | |
| 10 h 15 - 11 h 00 | 03. Cryptographie appliquée (45 min) | Hachage, sel, chiffrement symétrique et asymétrique, signature, TLS ; TP : casser une fuite de mots de passe, stocker correctement, chiffrer ; signer un modèle en option. |
| 11 h 00 - 11 h 10 | Pause | |
| 11 h 10 - 11 h 40 | 04. Authentification et contrôle d'accès (30 min) | Facteurs, MFA, mots de passe, JWT, moindre privilège, secrets ; TP : forger un JWT mal signé, débusquer des secrets. |
| 11 h 40 - 12 h 30 | Marge | Finir les TP du matin. |
| 12 h 30 - 13 h 30 | Déjeuner | |
| 13 h 30 - 14 h 15 | 05. Sécurité des applications (45 min) | OWASP Top 10, injection SQL, contrôle d'accès défaillant, désérialisation ; TP : attaquer puis corriger une API de données ; modèle `pickle` piégé en option. |
| 14 h 15 - 14 h 45 | 06. Protection des données et RGPD (30 min) | Classification, pseudonymisation, anonymisation, k-anonymat, RGPD ; TP : pseudonymiser et ré-identifier un jeu de données. |
| 14 h 45 - 15 h 00 | Pause | |
| 15 h 00 - 15 h 45 | 07. Sécurité des systèmes d'IA (45 min) | Empoisonnement, évasion, inférence, injection de prompt, OWASP LLM, AI Act ; TP : empoisonner un modèle (porte dérobée en option), détourner un assistant. |
| 15 h 45 - 15 h 55 | Pause | |
| 15 h 55 - 16 h 25 | 08. Détection et réponse aux incidents (30 min) | Défense en profondeur, journalisation, SIEM, réponse à incident, sauvegardes ; TP : enquêter dans des journaux web. |
| 16 h 25 - 16 h 40 | 09. Quiz final (15 min) | 20 questions pour valider la journée. |
| 16 h 40 - 17 h 00 | Marge | Bonus et relecture des points faibles du quiz. |

## 6. Méthodes pédagogiques

- **Formation animée** par un formateur ou une formatrice, qui peut intervenir en présentiel ou à distance selon le mode retenu.
- **Progression guidée** : les chapitres se suivent dans l'ordre, chacun s'appuyant sur le précédent, avec un accompagnement qui permet à chaque apprenant d'avancer à son rythme.
- Alternance d'une **théorie courte** et d'une **mise en pratique** : exercice, TP en Python ou étude de cas, avec correction repliée sous l'énoncé.
- **Laboratoire Docker isolé** : conteneur Python et API volontairement vulnérable, publiée uniquement sur la machine de l'apprenant.
- **Données personnelles et fictives** créées à partir du nom de l'apprenant : les réponses et les valeurs varient d'un apprenant à l'autre.
- **Cadre légal rappelé** : les attaques ne sont pratiquées que sur ses propres conteneurs, avec des données fictives ; toute intrusion sur un système d'autrui est un délit.
- **Quiz final** de 20 questions pour repérer les points à revoir.
- Les productions des chapitres 02 et 08 sont évaluées par le formateur ou la formatrice.

## 7. Moyens

- Support de cours en Markdown, organisé en chapitres numérotés, avec sommaire, glossaire et ressources.
- Laboratoire Docker fourni : image Python 3.12 avec `cryptography`, `PyJWT`, `pandas`, `scikit-learn`, `flask` et `requests`.
- API Flask volontairement vulnérable pour les TP du chapitre 05.
- Scripts de création des données d'entraînement et fichier de rendu `rendu.json`.
- Un poste de travail équipé de Docker Desktop (Windows, macOS) ou de Docker Engine avec le plugin Compose (Linux).
- La formation peut se dérouler en présentiel, en distanciel ou en mode mixte. En présentiel, le poste de travail est fourni ou installé sur place ; en distanciel, l'apprenant utilise son propre poste avec Docker et une connexion réseau ; en mode mixte, les deux modalités sont possibles.
- Un formateur ou une formatrice accompagne les apprenants, sur place ou à distance selon le mode retenu.

## 8. Modalités d'évaluation

L'évaluation repose sur un fichier unique, `rendu.json`, créé au chapitre 00 et complété à la fin de chaque TP. Il rassemble des réponses (mots de passe cassés, secret retrouvé, adresses des attaquants, par exemple) et des fichiers joints (scripts corrigés, jeu anonymisé, analyses rédigées). Les scripts joints sont exécutés et soumis à des attaques pour vérifier les corrections.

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

Les contenus sont fournis en Markdown, organisés en chapitres numérotés avec un sommaire, et les corrections sont repliées sous chaque énoncé. Le travail peut se faire au rythme de l'apprenant, avec l'accompagnement du formateur ou de la formatrice. Les travaux pratiques nécessitent l'installation de Docker sur le poste de travail. La formation peut se dérouler en présentiel, en distanciel ou en mode mixte ; en distanciel, une connexion réseau et un poste compatible avec Docker sont nécessaires.

## 10. Ressources

Chaque chapitre est présenté avec un résumé et sa portée pédagogique ; les chapitres de pratique indiquent le TP ou l'exercice associé. Les renvois aux objectifs désignent la section 4.

### Chapitre 00. Préparer son environnement

**Résumé.** Construction et vérification du laboratoire Docker, création du fichier de rendu et des données personnelles associées, avec un rappel du cadre légal des attaques.

**Portée pédagogique.** Il rend possibles les mises en pratique des objectifs 3 à 8 et installe la distinction entre environnement isolé et système réel.

**Exercice associé (préparation des objectifs 3 à 8, prise en main du laboratoire).** Prise en main du conteneur, création d'un fichier partagé avec le poste et question sur les risques de l'utilisateur `root`.

### Chapitre 01. Panorama et notions clés

**Résumé.** Familles d'attaques, profils d'attaquants, critères DICP et vocabulaire du risque, illustrés par des incidents réels.

**Portée pédagogique.** Il fonde l'objectif 1 et prépare l'objectif 2 par la distinction entre actif, menace, vulnérabilité et risque.

**Exercices associés (objectifs 1 et 2, notions de sécurité et vocabulaire du risque).** Classement d'incidents selon DICP et le type d'attaquant ; analyse des actifs d'une plateforme data et formulation d'un risque complet.

### Chapitre 02. Analyse de risques et modélisation des menaces

**Résumé.** Démarche de gestion des risques, matrice gravité et vraisemblance, référentiels (ISO 27001/27005, EBIOS RM, NIST CSF) et méthode STRIDE.

**Portée pédagogique.** Il porte l'objectif 2 et fournit les mesures de réduction mobilisées dans les chapitres suivants.

**Exercice associé (objectif 2, modélisation des menaces avec STRIDE).** Analyse STRIDE d'un pipeline de machine learning, évaluation de trois risques et choix d'un traitement ; la production est notée par le formateur ou la formatrice.

### Chapitre 03. Cryptographie appliquée

**Résumé.** Encodage, hachage et chiffrement ; stockage des mots de passe avec sel et fonction lente ; chiffrement authentifié, asymétrique, signature, TLS et gestion des clés.

**Portée pédagogique.** Il porte l'objectif 3 et prépare l'objectif 4 par le stockage des mots de passe et la manipulation des clés.

**TP associé (objectif 3, mise en œuvre des outils cryptographiques en Python).** Casser une fuite de mots de passe MD5 avec un dictionnaire, écrire un stockage scrypt, chiffrer un jeu de données en AES-GCM, signer un modèle en option.

### Chapitre 04. Authentification et contrôle d'accès

**Résumé.** Identification, authentification et autorisation ; facteurs et MFA ; recommandations sur les mots de passe ; JWT, OAuth et OpenID Connect ; moindre privilège, RBAC, ABAC et gestion des secrets.

**Portée pédagogique.** Il porte l'objectif 4 et relie la gestion des secrets aux objectifs 3 et 5.

**TP associés (objectif 4, sécurisation de l'authentification et gestion des secrets).** Forger un JWT après avoir retrouvé un secret HMAC faible ; débusquer des secrets dans un projet et proposer les corrections.

### Chapitre 05. Sécurité des applications

**Résumé.** OWASP Top 10, injection SQL et requêtes paramétrées, contrôle d'accès défaillant (IDOR), désérialisation `pickle` et développement sécurisé.

**Portée pédagogique.** Il porte l'objectif 5 et met en œuvre le moindre privilège et la réduction de la surface d'attaque abordés à l'objectif 4.

**TP associés (objectif 5, reconnaissance et correction des vulnérabilités applicatives).** Attaquer une API Flask vulnérable (injections, contournement de connexion, IDOR), puis la corriger ; analyser un modèle `pickle` piégé en option.

### Chapitre 06. Protection des données et RGPD

**Résumé.** Classification des données, principes et obligations du RGPD, violation de données, différence entre pseudonymisation et anonymisation, quasi-identifiants, k-anonymat et l-diversité.

**Portée pédagogique.** Il porte l'objectif 6 et contribue à la compétence du bloc BC05 sur l'exploitation des données personnelles dans le respect du RGPD.

**TP associé (objectif 6, protection des données personnelles et mesure du risque de réidentification).** Pseudonymiser un jeu de patients par HMAC, le ré-identifier par recoupement avec une liste électorale, mesurer le k-anonymat, puis produire un jeu anonymisé contrôlé.

### Chapitre 07. Sécurité des systèmes d'IA

**Résumé.** Attaques sur le cycle de vie d'un modèle (empoisonnement, porte dérobée, évasion, extraction, inférence d'appartenance), injection de prompt directe et indirecte, OWASP Top 10 pour les LLM, AI Act et recommandations de l'ANSSI.

**Portée pédagogique.** Il porte l'objectif 7 et prolonge les objectifs 2 (modélisation des menaces), 5 (injection) et 6 (données d'entraînement).

**TP associés (objectif 7, identification des menaces propres à l'IA et des parades).** Inverser des étiquettes pour dégrader un détecteur de fraude et implanter une porte dérobée en option ; détourner un assistant à base de LLM et le contenir par des contrôles hors du modèle.

### Chapitre 08. Détection et réponse aux incidents

**Résumé.** Défense en profondeur, hygiène, journalisation, SIEM, SOC et EDR, cycle de réponse à incident du NIST, notifications et sauvegardes 3-2-1.

**Portée pédagogique.** Il porte l'objectif 8 et relie la traçabilité au critère preuve de DICP, introduit à l'objectif 1.

**TP associé (objectif 8, exploitation des journaux et réponse à incident).** Enquêter dans un journal d'accès web pour reconstituer une reconnaissance, une injection SQL, une force brute et une exfiltration, puis rédiger un rapport d'incident noté par le formateur ou la formatrice.

### Chapitre 09. Quiz final

**Résumé.** Vingt questions à choix unique couvrant l'ensemble du cours, avec une correction qui renvoie au chapitre à revoir.

**Portée pédagogique.** Il permet à l'apprenant de vérifier les objectifs 1 à 8 ; le quiz n'est pas noté.

### Chapitre A. Glossaire et ressources

**Résumé.** Définitions des termes du cours et références institutionnelles et techniques pour aller plus loin.

**Portée pédagogique.** Il soutient la maîtrise du vocabulaire des objectifs 1 et 2 et l'approfondissement de tous les objectifs.

### Références

- Fiche RNCP40573, France Compétences : https://www.francecompetences.fr/recherche/rncp/40573/
- ANSSI, guide d'hygiène informatique : https://cyber.gouv.fr/publications/guide-dhygiene-informatique
- ANSSI, méthode EBIOS Risk Manager : https://cyber.gouv.fr/la-methode-ebios-risk-manager
- CNIL, sécurité des données personnelles : https://www.cnil.fr/fr/securite-des-donnees
- OWASP Top 10 : https://owasp.org/Top10/
- OWASP Top 10 for LLM Applications : https://genai.owasp.org/llm-top-10/
- MITRE ATT&CK : https://attack.mitre.org/
- MITRE ATLAS : https://atlas.mitre.org/
- NIST Cybersecurity Framework 2.0 : https://www.nist.gov/cyberframework

## 11. Mise à jour

- Dernière mise à jour : 7 décembre 2026.
- Version du cours : v1.1.3.
- Référentiel RNCP consulté le 7 décembre 2026 : https://www.francecompetences.fr/recherche/rncp/40573/
