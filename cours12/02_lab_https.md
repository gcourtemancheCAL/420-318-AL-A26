# Laboratoire - Génération de certificat et HTTPS

## Prérequis

- Une VM Debian avec accès Internet. 
	- Connecté vous au réseau tel qu'indiqué en classe.
	- Assurez-vous que l'accès au réseau est en mode bridged adapter.

## Objectif du laboratoire

Dans ce laboratoire, vous allez :
- Intercepter les requêtes HTTP faites en direction de votre serveur. Ainsi, vous allez pouvoir constater comment les informations sont en "claire".
- Générer un certificat TLS autosigné
- Configurer HTTPS sur apache2.
- Activer la redirection d'HTTP vers HTTPS.
- Capturer le trafic HTTPS et constater l'impacte du chiffrement


## Étape 1 - Installation des dépendances

La première étape consiste à s'assurer d'avoir apache2 d'installer sur votre système.

```bash
sudo apt update
sudo apt install apache2
```

Assurez-vous aussi d'avoir les outils suivants : 
- curl ou wget
- tcpdump

## Etape 2 - Capture HTTP

Utilisez tcpdump pour capturer le trafic HTTP : 

```bash
sudo tcpdump -i any -A 'tcp port 80'
```

Effectuer une requête HTTP vers votre serveur. Vous devriez voir la réponse HTTP se faire imprimer tel quel dans votre terminal.

NB : Vous pouvez activer tcpdump sur votre VM et faire votre requête à partir de votre machine hôte.

Vous pouvez aussi utilisez tmux pour gérer deux terminaux en même temps :

<img src="img/Pasted image 20261105103508.png" width="600" />

## Etape 3 - Génération d'un certificat HTTPS autosigné

Créer un dossier pour la clé et le certificat :

```bash
sudo mkdir -p /etc/apache2/ssl
```

Générez une clé privée et un certificat autosigné. Nous allons faire en sortes qu'il n'est valide que pour 365 jours :

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
	-keyout /etc/apache2/ssl/apache-selfsigned.key \
	-out /etc/apache2/ssl/apache-selfsigned.crt \
	-subj '/C=CA/ST=Quebec/L=Montreal/O=Cegep/OU=420-318/CN=localhost'
```

Normalement, il est préférable que le certificat soit générer par une autorité. Un certificat signé par une autorité reconnue permet d'authentifier un serveur (ce qui n'est pas possible avec un certificat autosigné). 

## Etape 4 - Activer HTTPS dans Apache2

Activer le module SSL et créez la configuration ssl par défaut:

```bash
sudo a2enmod ssl           # Activer le module ssl
sudo a2ensite default-ssl  # Crée une config par défaut pour ssl
```

On peut valider les modules créés en consultant le dossier `/etc/apache2/mods-enabled`. Les fichiers `ssl.conf` et `ssl.load` devraient y apparaitre.

Il va maintenant falloir modifier la configuration du site ssl pour utiliser les certificats que l'on vient de générer. 

Ouvrez le fichier `/etc/apache2/sites-available/default-ssl.conf` et changez les configurations SSLCertificateFile et SSLCertificateKeyFile afin de pointer vers vos nouveaux fichiers :
- `SSLCertificateFile /etc/apache2/ssl/apache-selfsigned.crt`
- `SSLCertificateKeyFile /etc/apache2/ssl/apache-selfsigned.key`

Une fois fait, redémarrez apache.

Si tout est correct, le service devrait maintenant écouter sur le port 443.

```bash
ss -ltnp | grep ':443'
```

Il devrait aussi répondre aux requêtes HTTPS : 

```bash
wget https://127.0.0.1/
```

## Étape 5 - Capture HTTPS

Capturez maintenant avec tcpdump une requête HTTPS. Vous ne devriez plus voir aucune information utile : les messages sont maintenant chiffrés. 

Si vous voyez encore le texte échangé ou que vous n'arrivez pas à capturer les messages : 
- Validez que l'url utilise le protocole https
- Validez que tcpdump capture bien le port 443

## Étape 6 - Redirection HTTP vers HTTPS

Lorsque HTTPS est disponible sur un serveur, il va être généralement préférable de s'assurer que toutes les requêtes passent par HTTPS et non HTTP. Nous pourrions désactiver le module HTTP mais ça pourrait amener des bris de fonctionalités. Il est donc généralement recommandé de rediriger le trafic HTTP vers HTTPS.

Activez le module de réécriture (permet d'effectuer des redirections) :

```bash
sudo a2enmod rewrite
```

Éditez la configuration du site HTTP :

```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

Dans le bloc `<VirtualHost *:80>`, ajoutez :

```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^/(.*)$ https://%{HTTP_HOST}/$1 [R=301,L]
```

Une fois fait, redémarrez apache.

Testez la redirection :

```bash
curl -I http://127.0.0.1/
```
