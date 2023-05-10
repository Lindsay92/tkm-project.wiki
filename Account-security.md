User account is a location on a network server to store a computer username, password and privileges.

Account user = key

Credential: an object which allows to identifier in unique way someone or a application. It is a identifier in order to access to our account, authentification way (mécanisme), suite de nombre et/ou de lettre identifiant + mot de passe (couple de données)

Rôle: permet de différencier les différents users et peut donner des privilèges de son compte utilisateur

credentials are stored on a database which are hosted on a server (wrong practice)

hash: algo qui va récupérer un texte est qui va le transformer en suite de caractères indéchiffrables

décrypté: récupérer un texte originel sans utiliser de clé (= par une attaque) déchiffré: récupérer un texte originel en utilisant une clé (vs chiffrage)

effet avalanche et longueur de hash (32 caractères)

SAH1 et MD5 sont à ne pas utiliser car ils ont été craqués cependant ils peuvent être servis pour d'autres causes (ex: comparer des données)

Hash n'est pas seulement pour la sécurité

Brut force attack: essayer toutes les combinaisons possible d'un mot de passe Dictionary attack: faire une list de MPD probables Rainbow table attack: prendre une liste de mot de dictionary attack -> calcul de données hash -> comparer le rainbow table avec les hash volés

Bcrypt algo de hashage David Mazière et Niels Provos création en 1999 chiffrement par bloc méthode pour obtenir des hash désigné pour être lent, pour mettre du temps à donner sa réponse

DES : il fait ou faisait 16 fois sa manipulation 12 tours = 4496 fois sa manipulation

salt: protection contre les rainbows attacks générés aléatoirement avec Bcrypt Motivation de salt: améliorer la qualité du MDP Pourquoi? les users choisissent des mauvais MDP donc le sel permet d'améliorer l'entrée

$dollar2$dollara$dollar12$dollar/22 first caracters avec le slash 31 caractères

4 premiers caractères : version of bcrypt 3 après : cost of 22 first caractères: hash of the salt le reste: hash of the key (31 caractères)