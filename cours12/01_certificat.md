# HTTPS et certificat

HTTPS est la 'variante' sécurisée de HTTP. 

Le format des requêtes et des réponses est entièrement régit par HTTP. On va donc parler des mêmes méthodes (GET, POST, HEAD, ...) et des mêmes codes de réponse (400, 200, 403, 500, ...).

Les messages HTTP sont sous format texte entièrement lisible par un être humain.

Un nouveau protocole - `TLS` va ensuite intervenir afin de réaliser les opérations suivantes : 
- Valider l'identité du serveur (couche 5)
- Établir un canal de communication sécurisé (couche 5)
- Chiffrer les messages HTTP (couche 6)

<img src="img/Pasted image 20261105085111.png" width="600" />

TLS va utiliser plusieurs procédés cryptographiques différents afin d'authentifier le serveur et de créer un canal de communication sécurisé :
	- Le hachage
	- Le chiffrement asymétrique
	- Le chiffrement symétrique

<img src="img/Pasted image 20261105085410.png" width="600" />

## Authentification du serveur

L'authentification du serveur se fait par le biais d'un certificat TLS contenant :
- Le nom de domaine
- L'entité (fiable et connue) ayant émise le certificat.
- La signature de l'autorité de certification
- La date d'expiration du certificat
- La clé publique de chiffrement asymétrique du serveur

La signature du certificat ressemble à : 
- Calcul le hash du certificat (sans la signature)
- L'autorité chiffre la signature à l'aide sa clé privée (ici, la clé privée est une clé de chiffrement).

La validation de la signature ressemble à :
- Calcul le hash du certificat (sans la signature)
- Déchiffrement de la signature avec la clé publique de l'autorité (ici, la clé publique est une clé de déchiffrement)
- Le hash qu'on a calculé devrait être égal au hash déchiffré.

## Chiffrement de la communication 

Pour l'échange de message, il doit être possible pour les deux parties d'à la fois chiffrer et déchiffrer les messages. Dans ce cas ci, le type de chiffrement le plus approprié serait le chiffrement symétrique. Par contre, on va devoir s'assurer que la clé de chiffrement est uniquement à chaque connexion.

Le serveur dispose de sa paire de clé asymétrique : une clé privée de déchiffrement et une clé publique de chiffrement.

Cette paire de clé va être utilisée afin de générer un clé symétrique pour le restant de la communication en suivant un algorithme similaire à celui ci : 
- Le serveur envoie sa clé publique (via le certificat) et une séquence aléatoire au client.
- Le client génère une séquence aléatoire. 
- Ce numéro de séquence est chiffré avec la clé publique du serveur.
- Le numéro de séquence chiffrée est retourné au serveur. Le serveur peut le déchiffrer avec sa clé privé.
- Le client et le serveur génèrent la clé de chiffrement symétrique en combinant les deux numéros de séquence.

