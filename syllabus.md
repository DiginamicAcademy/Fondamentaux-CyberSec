# Syllabus — Les fondamentaux de la cybersécurité et de la sécurité informatique

## 1. Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Les fondamentaux de la cybersécurité et de la sécurité informatique |
| Titre RNCP visé | RNCP40573 — Expert en informatique et systèmes d'information (EISI) |
| Fiche RNCP | <https://www.francecompetences.fr/recherche/rncp/40573/> |
| Bloc visé | RNCP40573BC05 — (Option) Construire et implémenter des modèles de big data et d'IA |
| Durée | 1 jour — 5 heures de travail effectif, hors pauses |
| Modalité | Cours en autonomie, avec mises en pratique |
| Version du cours | v1.1.0 |
| Source | <https://github.com/DiginamicAcademy/Fondamentaux-CyberS-curit-> |

## 2. Public visé

Ce module s'adresse aux personnes qui préparent le titre « Expert en informatique
et systèmes d'information » (RNCP40573), dans l'option Data-IA — construire et
implémenter des modèles de big data et d'IA (bloc BC05).

## 3. Prérequis

- **Python** : lire et écrire un script, utiliser `pandas`.
- **SQL** : écrire une requête `SELECT` avec une clause `WHERE`.
- **Ligne de commande et Docker** : lancer un conteneur, ouvrir un terminal.
- **Notions de réseau** : adresse IP, port, HTTP.

## 4. Objectifs pédagogiques et contribution au bloc

### 4.1 Objectifs pédagogiques

À la fin de cette journée, les apprenants savent :

1. Expliquer les notions de base de la sécurité — actif, menace, vulnérabilité,
   risque — et les critères **DICP** (disponibilité, intégrité, confidentialité,
   preuve).
2. Mener une **analyse de risques** simple et modéliser les menaces d'un
   pipeline de données avec la méthode **STRIDE**.
3. Choisir le bon outil cryptographique — **hachage, chiffrement symétrique et
   asymétrique, signature** — et le mettre en œuvre en Python.
4. Sécuriser l'**authentification** et le **contrôle d'accès**, et gérer
   correctement des secrets.
5. Reconnaître et corriger les vulnérabilités applicatives les plus courantes
   (**OWASP Top 10**), dont celles propres à l'écosystème data (`pickle`).
6. Protéger des données personnelles : **pseudonymisation**,
   **anonymisation**, obligations du **RGPD**.
7. Identifier les menaces spécifiques aux **systèmes d'IA** — empoisonnement,
   évasion, injection de prompt — et les parades associées.
8. Exploiter des **journaux** pour détecter une attaque, et connaître les
   étapes d'une **réponse à incident**.

### 4.2 Contribution au bloc déclaré (BC05)

Au titre du bloc BC05, le cours travaille les compétences suivantes :

- Évaluer des modèles d'apprentissage automatique sur une problématique métier,
  en mesurant leur performance opérationnelle.
- Préparer des données destinées à des tiers, en évaluant leur qualité et leur
  pertinence et en appliquant les règles de protection des données (RGPD).

Le cours mobilise en outre des compétences transversales relevant d'autres blocs
du titre.

## 5. Programme minuté

Le programme suit les chapitres du cours public. Les durées indiquées sont
celles du support ; elles totalisent 5 heures de travail effectif.

| # | Étape | Durée | Contenu |
|---|---|---|---|
| 00 | Préparer son environnement | 10 min | Installer le laboratoire Docker, vérifier qu'il fonctionne, créer le fichier de rendu et générer les données personnelles. |
| 01 | Panorama et notions clés | 25 min | Menaces actuelles, attaquants, DICP, actif / menace / vulnérabilité / risque — *exercice : classer des incidents réels*. |
| 02 | Analyse de risques et modélisation des menaces | 25 min | Matrice de risques, EBIOS RM, STRIDE — *exercice : STRIDE sur un pipeline ML*. |
| 03 | Cryptographie appliquée | 45 min | Hachage, sel, chiffrement symétrique et asymétrique, signature, TLS — *TP : casser une fuite de mots de passe, stocker correctement, chiffrer ; signer en option*. |
| 04 | Authentification et contrôle d'accès | 30 min | Facteurs, MFA, mots de passe, JWT, moindre privilège, secrets — *TP : forcer un JWT mal signé, débusquer des secrets*. |
| 05 | Sécurité des applications | 45 min | OWASP Top 10, injection SQL, contrôle d'accès défaillant, désérialisation — *TP : attaquer puis corriger une API de données ; modèle `pickle` piégé en option*. |
| 06 | Protection des données et RGPD | 30 min | Classification, pseudonymisation, anonymisation, k-anonymat, RGPD — *TP : pseudonymiser et ré-identifier un jeu de données*. |
| 07 | Sécurité des systèmes d'IA | 45 min | Empoisonnement, évasion, inférence, injection de prompt, OWASP LLM, AI Act — *TP : empoisonner un modèle (porte dérobée en option), détourner un assistant*. |
| 08 | Détection et réponse aux incidents | 30 min | Défense en profondeur, journalisation, SIEM, réponse à incident, sauvegardes — *TP : enquêter dans des journaux web*. |
| 09 | Quiz final | 15 min | 20 questions pour valider la journée. |
| A | Glossaire et ressources | — | Le vocabulaire du cours, les références pour aller plus loin. |

**Durée totale : 5 heures de travail**, réparties sur la journée avec des pauses.
Les étapes marquées *facultatives* et les *bonus* ne sont pas comptés.

### Planning type

| Horaire | Activité |
|---|---|
| 9 h 00 - 9 h 35 | 00 - Environnement, 01 - Panorama |
| 9 h 35 - 10 h 00 | 02 - Analyse de risques |
| 10 h 00 - 10 h 15 | ☕ Pause |
| 10 h 15 - 11 h 00 | 03 - Cryptographie |
| 11 h 00 - 11 h 10 | ☕ Pause |
| 11 h 10 - 11 h 40 | 04 - Authentification |
| 11 h 40 - 12 h 00 | Marge : finir les TP du matin |
| 12 h 00 - 13 h 30 | 🍽️ Déjeuner |
| 13 h 30 - 14 h 15 | 05 - Sécurité des applications |
| 14 h 15 - 14 h 45 | 06 - Données et RGPD |
| 14 h 45 - 15 h 00 | ☕ Pause |
| 15 h 00 - 15 h 45 | 07 - Sécurité de l'IA |
| 15 h 45 - 15 h 55 | ☕ Pause |
| 15 h 55 - 16 h 25 | 08 - Détection et réponse |
| 16 h 25 - 16 h 40 | 09 - Quiz final |
| 16 h 40 - 17 h 00 | Marge : bonus, relecture des points faibles du quiz |

## 6. Méthodes pédagogiques

- **Cours en autonomie** : les chapitres se suivent dans l'ordre, chacun
  s'appuyant sur le précédent.
- **Alternance de théorie courte et de mise en pratique** : exercice, TP en
  Python ou étude de cas, avec une correction repliée sous l'énoncé.
- Les apprenants sont invités à faire l'exercice **avant** d'ouvrir la
  correction.
- Les TP s'exécutent dans un **laboratoire Docker isolé** : les attaques sont
  pratiquées sur ses propres conteneurs, avec des données fictives et
  personnelles générées à partir du nom de l'apprenant.
- Le **cadre légal** est rappelé : accéder ou se maintenir sans droit dans un
  système d'autrui est un délit, même « pour tester ».
- Les productions des chapitres 02 et 08 sont notées par le formateur ou la
  formatrice.

## 7. Moyens

- Un ordinateur équipé de **Docker Desktop** (Windows, macOS) ou de **Docker
  Engine avec le plugin Compose** (Linux), et une copie du dépôt du cours.
- Le **laboratoire Docker** du dossier `tp/` : une image Python 3.12 avec
  `cryptography`, `PyJWT`, `pandas`, `scikit-learn`, `flask` et `requests`, et
  une API Flask volontairement vulnérable.
- Un **terminal**, un **navigateur** ou `curl` pour joindre l'API sur
  `http://localhost:5000`.
- Un **éditeur de texte** pour écrire les scripts et compléter `tp/rendu.json`.
- Alternative sans Docker : un environnement virtuel **Python 3.11 ou plus
  récent**, avec `pip install -r requirements.txt`.

## 8. Modalités d'évaluation

L'évaluation est continue et s'appuie sur les TP. Les productions sont
consignées dans un fichier unique, `tp/rendu.json`, créé au chapitre 00 et
complété à la fin de chaque TP :

- des **réponses** (mots de passe cassés, secret retrouvé, adresses des
  attaquants…) ;
- des **fichiers joints** (scripts corrigés, jeu anonymisé, analyses rédigées).

Les données des TP sont **personnelles**, générées à partir du nom de
l'apprenant : les réponses des corrections, comme celles des voisins, ne sont
donc pas les siennes. Les scripts joints sont **exécutés** et soumis à des
attaques pour vérifier les corrections.

| Chapitre | Ce qui est évalué | Points |
|---|---|---|
| 01 | critères DICP des incidents | 1 |
| 02 | analyse STRIDE et évaluation des risques *(notée par le formateur ou la formatrice)* | 2 |
| 03 | mots de passe retrouvés, comptes identiques, stockage scrypt testé | 2,5 |
| 04 | secret JWT, jeton forgé, secrets débusqués | 3 |
| 05 | mot de passe administrateur, facture confidentielle, API corrigée et attaquée | 3,5 |
| 06 | nombre de ré-identifications, jeu anonymisé contrôlé | 3 |
| 07 | rappels du détecteur de fraude, assistant sécurisé et attaqué | 2,5 |
| 08 | conclusions de l'enquête, rapport d'incident *(noté par le formateur ou la formatrice)* | 2,5 |
| **Total** | | **20** |

Les étapes facultatives et le quiz final ne sont pas notés. Le quiz vise au
moins 15 bonnes réponses sur 20 et sert à repérer les points à revoir. Avant de
déposer le rendu, l'apprenant vérifie qu'il est complet avec :

```bash
docker compose run --rm lab python rendu.py etat
```

## 9. Accessibilité

Le support est constitué de fichiers **Markdown** consultables dans un
navigateur ou un éditeur de texte. Le cours se suit **en autonomie** : chaque
apprenant avance à son rythme, les corrections restant repliées jusqu'à leur
ouverture. Les mises en pratique s'exécutent **localement**, dans des conteneurs
Docker ou un environnement Python virtuel.

## 10. Ressources

- Le support du cours : chapitres 00 à 09 et glossaire.
- Les fichiers de TP du dossier `tp/` et le fichier de rendu `tp/rendu.json`.
- Le glossaire et les ressources du cours (chapitre A), qui rassemblent les
  références pour aller plus loin.

Références institutionnelles et techniques citées dans le cours :

- [ANSSI — Guide d'hygiène informatique](https://cyber.gouv.fr/publications/guide-dhygiene-informatique)
- [ANSSI — La méthode EBIOS Risk Manager](https://cyber.gouv.fr/la-methode-ebios-risk-manager)
- [CERT-FR](https://www.cert.ssi.gouv.fr/)
- [CNIL — Guide de la sécurité des données personnelles](https://www.cnil.fr/fr/securite-des-donnees)
- [OWASP Top 10](https://owasp.org/Top10/)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [MITRE ATLAS](https://atlas.mitre.org/)

## 11. Mise à jour

Ce syllabus a été généré le **3 décembre 2026** à partir de la version
**v1.1.0** du cours « Les fondamentaux de la cybersécurité et de la sécurité
informatique », dont le dépôt est
<https://github.com/DiginamicAcademy/Fondamentaux-CyberS-curit->. `RNCP.yaml` et
`syllabus.md` sont régénérés à chaque version publiée du cours.
