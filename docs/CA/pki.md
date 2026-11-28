# DOCUMENTATION TECHNIQUE
## Mise en place d'une infrastructure à clés publiques (PKI) avec OpenSSL

**Projet :** Sécurisation de l'application Web JIRAMA  
**Serveur :** Ubuntu Server  
**Serveur Web :** Nginx  
**Autorité de certification :** Jirama Web CA  
**Nom de domaine :** app.jirama.mg  
**Protocole :** HTTPS / TLS  
**Outil de gestion des certificats :** OpenSSL

---

# 1. Présentation générale

## 1.1. Définition d'une PKI

Une infrastructure à clés publiques (PKI – Public Key Infrastructure) est un ensemble de composants matériels, logiciels, procédures et politiques permettant de gérer les clés cryptographiques et les certificats numériques.

Elle permet notamment de :
- Authentifier l'identité des serveurs et des utilisateurs.
- Établir des communications sécurisées.
- Garantir l'intégrité des échanges.
- Chiffrer les communications.
- Gérer le cycle de vie des certificats numériques.

Dans notre projet, la PKI est utilisée pour sécuriser les communications entre les utilisateurs et le serveur Web hébergeant l'application de gestion du personnel.

## 1.2. Architecture mise en place

L'infrastructure repose sur une autorité de certification privée appelée **Jirama Web CA**.

L'architecture logique est la suivante :

```text
             Jirama Web CA
          (Autorité de certification)
                    |
                    |
             Certificat CA
                    |
                    |
          Signature du certificat
                    |
                    |
             app.jirama.mg
            (Serveur Nginx)
                    |
                    |
             HTTPS / TLS
                    |
          ---------------------
          |         |         |
       Android   Ordinateur  iPhone
        Client     Client     Client
```

L'autorité de certification signe le certificat du serveur. Les clients doivent ensuite faire confiance à cette autorité pour pouvoir vérifier l'identité du serveur.

---

# 2. Préparation de l'environnement

## 2.1. Installation d'OpenSSL

OpenSSL est un outil permettant de générer des clés cryptographiques, de créer des demandes de signature de certificats et de gérer les certificats numériques.

Installation :

```bash
sudo apt update
sudo apt install openssl -y
```

Vérification :

```bash
openssl version
```

## 2.2. Création de l'arborescence de l'autorité de certification

Nous avons créé un répertoire dédié à notre autorité de certification :

```bash
sudo mkdir -p /root/pki-jirama-web/{certs,crl,newcerts,private}
```

Les différents répertoires ont les fonctions suivantes :

| Répertoire | Fonction |
|---|---|
| certs | Stockage des certificats |
| crl | Stockage des listes de révocation |
| newcerts | Archivage des certificats émis |
| private | Stockage des clés privées |

Création des fichiers de gestion :

```bash
sudo touch /root/pki-jirama-web/index.txt
sudo sh -c 'echo 1000 > /root/pki-jirama-web/serial'
```

Le fichier `index.txt` sert à enregistrer les certificats gérés par l'autorité de certification. Le fichier `serial` permet de gérer les numéros de série des certificats.

---

# 3. Création de l'autorité de certification (CA)

## 3.1. Génération de la clé privée de la CA

La première étape consiste à générer la clé privée de l'autorité de certification.

Dans notre infrastructure, nous avons utilisé une clé RSA de 4096 bits protégée par un chiffrement AES-256.

La clé privée est stockée dans :

```text
/root/pki-jirama-web/private/ca.key
```

Cette clé est particulièrement sensible : toute personne qui la possède peut potentiellement signer des certificats au nom de notre autorité.

Elle doit donc être protégée par un mot de passe fort et des permissions restrictives.

## 3.2. Création du certificat racine

À partir de la clé privée, nous avons créé un certificat racine auto-signé.

Informations du certificat :

| Champ | Valeur |
|---|---|
| Pays | MG |
| Région | Vakinankaratra |
| Localité | Antsirabe |
| Organisation | Jirama |
| Unité organisationnelle | Infrastructure IT |
| Common Name | Jirama Web CA |
| Algorithme | RSA 4096 |
| Signature | SHA-256 avec RSA |
| Validité | 10 ans |

Le certificat public est enregistré dans :

```text
/root/pki-jirama-web/certs/ca.crt
```

Contrairement à la clé privée, le certificat public peut être distribué aux appareils clients.

## 3.3. Vérification du certificat racine

Pour afficher les informations du certificat :

```bash
openssl x509 \
-in /root/pki-jirama-web/certs/ca.crt \
-text -noout
```

Il faut notamment vérifier la présence de :

```text
X509v3 Basic Constraints: critical
    CA:TRUE
```

Cette extension indique que le certificat appartient à une autorité de certification.

---

# 4. Préparation du certificat serveur

Après avoir créé l'autorité de certification, nous devons générer un certificat destiné au serveur Web Nginx.

## 4.1. Création du répertoire SSL

Les fichiers du serveur sont stockés dans :

```bash
sudo mkdir -p /etc/nginx/ssl
```

Ce répertoire contient :
- La clé privée du serveur.
- La demande de signature de certificat (CSR).
- Le certificat signé par l'autorité.

## 4.2. Génération de la clé privée du serveur

Nous avons généré une clé privée RSA de 2048 bits.

Fichier :

```text
/etc/nginx/ssl/app.jirama.mg.key
```

Cette clé sera utilisée par Nginx pendant les négociations TLS.

Protection des permissions :

```bash
sudo chmod 600 /etc/nginx/ssl/app.jirama.mg.key
```

Il est important de distinguer cette clé de celle de l'autorité de certification :

- `ca.key` signe les certificats.
- `app.jirama.mg.key` permet au serveur de prouver son identité pendant les connexions TLS.

## 4.3. Création de la demande de signature (CSR)

Une CSR (Certificate Signing Request) est une demande contenant les informations d'identité du serveur ainsi que sa clé publique.

Elle est générée à partir de la clé privée du serveur.

La demande concerne le nom de domaine :

```text
app.jirama.mg
```

Elle contient notamment :
- Le pays : MG.
- L'organisation : Jirama.
- L'unité organisationnelle : Infrastructure IT.
- Le nom commun : app.jirama.mg.
- Le nom alternatif : DNS:app.jirama.mg.

Fichier généré :

```text
/etc/nginx/ssl/app.jirama.mg.csr
```

Pour examiner la demande :

```bash
openssl req \
-in /etc/nginx/ssl/app.jirama.mg.csr \
-text -noout
```

---

# 5. Signature du certificat serveur

## 5.1. Préparation des extensions du certificat

Avant de signer la demande, nous avons créé le fichier :

```text
/root/pki-jirama-web/server.ext
```

Son contenu :

```ini
authorityKeyIdentifier = keyid,issuer
basicConstraints = critical,CA:FALSE
keyUsage = critical,digitalSignature,keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = DNS:app.jirama.mg
```

Explication :

| Extension | Fonction |
|---|---|
| authorityKeyIdentifier | Identifie l'autorité ayant signé le certificat |
| basicConstraints | Indique que le certificat n'est pas une CA |
| keyUsage | Définit les utilisations cryptographiques autorisées |
| extendedKeyUsage | Autorise l'authentification d'un serveur TLS |
| subjectAltName | Définit les noms DNS couverts par le certificat |

L'extension `subjectAltName` est particulièrement importante : les navigateurs modernes vérifient le nom de domaine à partir de cette extension.

## 5.2. Signature de la CSR

Nous avons ensuite signé la demande avec la clé privée de notre autorité de certification.

Commande utilisée :

```bash
sudo openssl x509 -req \
-in /etc/nginx/ssl/app.jirama.mg.csr \
-CA /root/pki-jirama-web/certs/ca.crt \
-CAkey /root/pki-jirama-web/private/ca.key \
-CAcreateserial \
-out /etc/nginx/ssl/app.jirama.mg.crt \
-days 397 \
-sha256 \
-extfile /root/pki-jirama-web/server.ext
```

Le certificat signé est enregistré dans :

```text
/etc/nginx/ssl/app.jirama.mg.crt
```

Le certificat possède une durée de validité de 397 jours.

## 5.3. Vérification du certificat serveur

Pour afficher les informations du certificat :

```bash
openssl x509 \
-in /etc/nginx/ssl/app.jirama.mg.crt \
-text -noout
```

Il faut notamment vérifier :
- L'émetteur : Jirama Web CA.
- Le sujet : app.jirama.mg.
- La présence de `CA:FALSE`.
- L'usage étendu : TLS Web Server Authentication.
- Le SAN : DNS:app.jirama.mg.

## 5.4. Vérification de la chaîne de confiance

Nous avons vérifié que le certificat serveur était bien signé par notre CA :

```bash
sudo openssl verify \
-CAfile /root/pki-jirama-web/certs/ca.crt \
/etc/nginx/ssl/app.jirama.mg.crt
```

Résultat obtenu :

```text
/etc/nginx/ssl/app.jirama.mg.crt: OK
```

Ce résultat confirme que le certificat serveur peut être vérifié à partir du certificat racine fourni.

---

# 6. Configuration de Nginx avec HTTPS

## 6.1. Configuration du certificat

Les fichiers nécessaires à Nginx sont :

```text
/etc/nginx/ssl/app.jirama.mg.crt
/etc/nginx/ssl/app.jirama.mg.key
```

Le certificat public et la clé privée sont déclarés dans le bloc serveur HTTPS :

```nginx
server {
    listen 192.168.50.1:443 ssl;
    server_name app.jirama.mg;

    ssl_certificate /etc/nginx/ssl/app.jirama.mg.crt;
    ssl_certificate_key /etc/nginx/ssl/app.jirama.mg.key;

    root /var/www/jirama;
    index index.html;

    location /api/ {
        proxy_pass http://127.0.0.1:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        client_max_body_size 3m;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Cette configuration permet :
- De servir le frontend React.
- De transmettre les requêtes API à FastAPI.
- De chiffrer les communications entre les clients et Nginx.

## 6.2. Ajout des en-têtes de sécurité

Nous avons utilisé le fichier :

```text
/etc/nginx/snippets/jirama-securite.conf
```

Contenu :

```nginx
add_header X-Frame-Options "DENY" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "no-referrer" always;
```

Ces directives renforcent la protection des navigateurs contre certains risques liés à l'intégration de contenu, au type MIME et à la transmission des informations de provenance.

## 6.3. Redirection HTTP vers HTTPS

Pour forcer les utilisateurs à utiliser HTTPS, nous avons ajouté un bloc serveur dédié au port 80 :

```nginx
server {
    listen 192.168.50.1:80;
    server_name app.jirama.mg;

    return 301 https://$host$request_uri;
}
```

La directive `301` indique une redirection permanente.

Ainsi :

```text
http://app.jirama.mg
```

est automatiquement redirigé vers :

```text
https://app.jirama.mg
```

## 6.4. Vérification et rechargement de Nginx

Vérification de la configuration :

```bash
sudo nginx -t
```

Rechargement :

```bash
sudo systemctl reload nginx
```

---

# 7. Tests et validation

Plusieurs tests ont été effectués pour vérifier le fonctionnement de la PKI et du serveur HTTPS.

## 7.1. Test de la redirection HTTP

Commande :

```bash
curl -I \
--resolve app.jirama.mg:80:192.168.50.1 \
http://app.jirama.mg
```

Résultat obtenu :

```text
HTTP/1.1 301 Moved Permanently
Location: https://app.jirama.mg/
```

La redirection fonctionne correctement.

## 7.2. Test de la connexion HTTPS

Après avoir installé le certificat racine dans le magasin de certificats Ubuntu, nous avons exécuté :

```bash
curl -I \
--resolve app.jirama.mg:443:192.168.50.1 \
https://app.jirama.mg
```

Résultat obtenu :

```text
HTTP/1.1 200 OK
```

Ce résultat confirme que le serveur répond correctement en HTTPS et que la vérification du certificat ne génère pas d'erreur sur cette machine.

## 7.3. Vérification des en-têtes HTTP

La réponse du serveur contenait également :

```text
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
```

Les en-têtes de sécurité sont donc bien transmis aux clients.

---

# 8. Déploiement du certificat CA sur les clients

La dernière étape consiste à distribuer le certificat public de l'autorité de certification aux appareils qui doivent accéder à l'application.

Le fichier à distribuer est :

```text
/root/pki-jirama-web/certs/ca.crt
```

Il ne faut jamais distribuer :

```text
/root/pki-jirama-web/private/ca.key
```

## 8.1. Installation sur Ubuntu

Copie du certificat :

```bash
sudo cp /root/pki-jirama-web/certs/ca.crt \
/usr/local/share/ca-certificates/jirama-web-ca.crt
```

Actualisation du magasin :

```bash
sudo update-ca-certificates
```

Cette opération permet à Ubuntu de faire confiance aux certificats signés par Jirama Web CA.

## 8.2. Installation sur Android

L'installation sur Android sera effectuée ultérieurement.

La procédure prévue est la suivante :

1. Télécharger le certificat public CA.
2. Ouvrir les paramètres de sécurité du téléphone.
3. Accéder à la gestion des certificats.
4. Installer le certificat comme certificat d'autorité.
5. Vérifier l'accès à `https://app.jirama.mg`.

Certaines applications Android peuvent toutefois refuser les CA installées par l'utilisateur. Le comportement dépend notamment de leur configuration de sécurité.

## 8.3. Installation sur iOS

Sur iPhone, le certificat doit être installé sous forme de profil, puis la confiance SSL/TLS doit être activée dans les réglages de confiance des certificats.

---

# 9. Bonnes pratiques de sécurité

Pour assurer la sécurité et la fiabilité de la PKI, plusieurs précautions doivent être respectées.

### Protection des clés privées

- Protéger la clé privée de la CA avec un mot de passe robuste.
- Limiter strictement l'accès au répertoire `/root/pki-jirama-web/private`.
- Ne jamais transmettre la clé privée de la CA aux utilisateurs.
- Sauvegarder les clés privées dans un emplacement sécurisé.

### Gestion des certificats

- Contrôler les dates d'expiration.
- Renouveler les certificats avant leur expiration.
- Révoquer les certificats compromis.
- Conserver un historique des certificats émis.
- Mettre en place une procédure de sauvegarde de la PKI.

### Sécurité de l'infrastructure

- Autoriser uniquement les protocoles TLS modernes.
- Maintenir OpenSSL et Nginx à jour.
- Surveiller les connexions et les journaux du serveur.
- Vérifier régulièrement la configuration TLS.

---

# 10. Conclusion

La mise en place de cette PKI privée a permis de créer une chaîne de confiance interne pour sécuriser les communications avec l'application Web `app.jirama.mg`.

La création d'une autorité de certification privée, la génération d'une clé serveur, la création d'une CSR et la signature du certificat ont permis d'établir une identité numérique pour le serveur.

L'intégration du certificat dans Nginx a ensuite permis d'activer HTTPS et de rediriger automatiquement les connexions HTTP vers HTTPS.

Les tests réalisés avec OpenSSL et Curl ont confirmé le bon fonctionnement de la chaîne de certification et du service HTTPS sur le serveur Ubuntu.

La distribution du certificat racine aux appareils clients constituera la prochaine étape pour généraliser la confiance envers cette autorité de certification au sein du réseau.

---

**Fin de la documentation**

**Projet :** Infrastructure serveur sécurisée – JIRAMA  
**Composants :** OpenSSL, PKI privée, Nginx, HTTPS/TLS  
