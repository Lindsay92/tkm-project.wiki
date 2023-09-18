oral1:
sign in, sign up,
welcome... btn logout,
create,
update,
"search",
delete,

* Pitch présentation en anglais : qui je suis ? pourquoi je suis là ? résumé du projet.
* Sommaire: besoins/conception/implémentation/tests/résolution de pb/démos/conclusion
* Slide 3: (optionnel) petit rappel du projet

## Besoins:
* Benchmark&persona : persona pour déterminer et les obkectifs pour le développement de l'appli
* Cas d'utilisation (UML)
* Objectifs:
1. feature et priorités
2. éco-conception (ex: dtos)
3. ergonomie, accessibilité, comptabilité
4. bonne pratique et performance (ex: dtos, design pattern, anglais pour le nommage, YAGNI, KISS, SRP)
* Kanban: mise en place d'un workflow
* US: 1 exemple, explication US + corps d'une US

## Conception:
* Site map
* Zoning
* Wireframe
* Charte graphique
* Architecture multicouches: présentation (rendu, interaction)/logique métier (règles de gestion, appels API externes) /données (persitance, intégrité) => validation des saisies de l'utilisateurs, sécurité, montrer les avantages et inconvénients
* Stack: HTML CSS JSS => vscode / Spring => Eclipse (j'ai choisis API REST donc choix de framework qui réalise des API REST) / postgres => bdeaver (base de données relationnelle, pourquoi ? quel intérêt ? support les transactions qui garantit les données)
* MCD
* MLD
* Diagramme de classes (classes de mes entités java)
* Diagramme de déploiement
* Infrastructure et architecture (hébergement)
* Diagramme de séquence

## Implémentation:
* Projet front end (screenshot de l'architecture de mon projet sur vscode, explication sur le rangement de mon code)
* Single page application: index.html (explication déjà dans slide architecture)
* Initialisation du front: main.js
* Routes
* Composant HTML: 2 slides Template et Script et comment ça communique (data binding)
* Guard: extrait de fonctions JS: si je suis authentifiée ou pas
* Communication avec le back end: Axios mieux les fetch en natif. Exemple les interceptors qui seront appelés à chaque fois por stocker les tokens
* API: extrait des packages: screenshot organisation du back, structure
* Controller
* DTO(inputs): contraintes des validations qui permettent de mettre des contraintes dans mes endpoints
* Service: ex méthode create/explication @Transactional
* Entity: mapping avec les tables et les colonnes de mes tables avec entité
* Repository: traduction des requêtes SQL, dernières couches avant d'accéder à la bdd
* MPD: instruction SQL qui va créer un modèle physique de notre bdd + exemple CREATE TABLE, parler clé primaire et étrangère
* Autorisation et authentification: JWT/signature symétrique/durée illimitée/session storage/identifiant&rôle et payload)

## Tests:
* TDD
* Tests unitaires

## Résolutions de problèmes: 
* un bug ou un besoin d'une problématique nouvelle, comment résoudre avec screenshot: google avec surlignement en jaune les mots clés, la date..., implémentation de la solution

## Démos de l'application:
* Scénario, voir si responsive

## Conclusion:
* Résumé
* SG
