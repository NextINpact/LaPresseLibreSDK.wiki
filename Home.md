# Wiki SDK La Presse Libre

![logo](https://github.com/NextINpact/LaPresseLibreSDK/blob/master/logo-lpl.png "Logo LPL")

Ce document a pour but de faciliter votre implémentation du SDK de votre choix au sein de votre solution pour pouvoir communiquer avec la plateforme La Presse Libre. 

## Implémentation
### Démarrage
Différents SDK sont mis à votre disposition pour vous aider à implémenter les web service La Presse Libre selon la technologie utilisée sur votre plateforme. 
Voici la liste des SDK proposés :
- PHP
- ASP.NET
- NodeJS 

Une documentation propre à chaque SDK vous sera fournie en complément de ce document dans lequel vous trouverez des précisions liées à la technologie employée.

### Configuration
Avant de commencer l’implémentation des web services, assurez-vous que votre application est correctement configurée. Voici comment procéder

### Généralités
Le message envoyé et attendu en réponse par LPL pour chaque web-service est au format **JSON**.
Pour sécuriser les connexions entre les différentes plateformes partenaires, il sera nécessaire d’utiliser un chiffrement HTTPS. 
Pour vérifier l’identité des plateformes lors d’échange d’informations, des headers supplémentaires seront ajoutés dans chaque requête http. 
Ils auront pour caractéristiques : 

| Nom de la clé      | Valeur                                                                                                                                   | Description                                                                                                                                                                                  |
|--------------------|------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| X-PART             | Int32                                                                                                                                    | Code identifiant un partenaire                                                                                                                                                               |
| X-TS               | Timestamp format Unix : 1425629261 (précision à la seconde)                                                                              | Date et heure d’envoi de la transaction. Permet de limiter les attaques de type « replay »                                                                                                   |
| X-LPL              | String : Signature hachée composée d’un code secret connu uniquement par LPL et ses partenaires, d’un code partenaire et d’un timestamp. | Signature permettant d’identifier la provenance de la transaction.                                                                                                                           |
| X-CTX (facultatif) | String : « TEST »                                                                                                                        | Cette attribut sera ajouter au header dans le cas d’un test. S’il est présent, le partenaire devra simplement retourner une réponse valide sans effectuer les traitement en base de données. |

Chaque partenaire se verra remettre un code secret qui ne devra absolument pas transiter d’une plateforme à une autre. 
Pour vérifier l’identité de l’émetteur du message, il sera nécessaire de comparer la valeur du header X-LPL avec celle résultant de la fonction de hachage **SHA-1** des valeurs de X-TS, X-PART et du code secret fourni. Si les deux signatures correspondent cela signifie que l’émetteur est de confiance. 

La signature sera présentée comme suit : 1+1425630521+a285b6478b254 (X-PART + X-TS + code secret)

Les 3 parties de la signature seront séparées par des signes " + " pour faciliter leur différenciation. Il est donc important que les valeurs ne contiennent pas de signe " + " auquel cas elles ne pourront plus être différenciées.

Voici un exemple de signature hachée via SHA-1 telle qu’on la retrouvera dans le header http : afba34a2a11ab13eeba5d0a7aa22bbb6120e177b

Le récepteur devra construire la signature qu’il attend (X-PART + X-TS + code secret), effectué un hachage **SHA-1** puis comparer la signature obtenue avec celle présente dans le header X-LPL. Si les deux signatures correspondent, la transaction est acceptée.  

Pour construire la signature, le récepteur devra récupérer :
- Le code partenaire : Chaque partenaire aura un code unique qu’il devra stocker dans le fichier de configuration de son application. Il va lui permettre de vérifier que le message lui est destiné.
- Le timestamp : Présent dans le header http. Il va permettre de limiter les attaques de type « replay » consistant à intercepter des paquets de données et à les retransmettre tels quel (sans aucun déchiffrement) au serveur de destination. Il faudra donc vérifier l’intervalle entre les différentes transactions et les rejeter si le délai est trop long.
- Le code secret : Permet d’identifier l’expéditeur du message. Il sera également stocké dans le fichier de configuration de l’application.

Pour des raisons de sécurités supplémentaires, lorsque le body des requêtes http contiendrons des informations (requêtes POST, PUT), elles seront chiffrées à l’aide d’un algorithme de chiffrement **AES utilisant une clé de 256 bits** puis codé en **base64**. Les partenaires devront donc implémenter les algorithmes de chiffrement/déchiffrement pour pouvoir lire et envoyer les données.

### Web-Service de vérification de comptes existants
Ce service a pour but de récupérer des informations utilisateur sur une plateforme partenaire à partir de paramètres fournis par LPL.

_URL d’appel_ : https://<nom_de_domaine_partenaire>/ws/verification ?crd=<credentials>
_Type de requête HTTP_ : GET
_Modèle de données_ : Ces modèles vous seront fournis avec le SDK

#### Paramètres d'entrée
| Nom             | Valeur | Description                    | Requis |
|-----------------|--------|--------------------------------|--------|
| Mail            | String | Mail de l’utilisateur          | Non    |
| Password        | String | Mot de passe de l’utilisateur  | Non    |
| CodeUtilisateur | String | Identifiant utilisateur unique | Oui    |

Dans le cas où une correspondance est trouvée côté partenaire, ce dernier devra stocker en base de données le code utilisateur transmis dans la requête. Ceci va permettre d’identifier de manière unique le compte partenaire à n’importe quel moment même dans le cas où l’utilisateur aurait changé l’adresse mail de son compte côté partenaire ou côté LPL.

Pour des raisons de sécurité, les identifiants ne passent pas en clair dans les paramètres de l’url. Ils ont été préalablement chiffrés côté LPL avec l’algorithme de chiffrement **AES avec une clé de 256 bits puis codé en base64**. La clé de chiffrement et de déchiffrement sera commune aux deux plateformes. Les identifiants après chiffrement ne forment donc qu’un seul paramètre nommé « crd ».  

Exemple :
https://<nom_de_domaine>/ws/verif?crd=EAAAAN0IgBKpv388vEIGMolrwNM2s/CmbTWzgusRYCCESiu6LjN95xf7ojfJHYQpCAq6G+zKK/WsrNSnKHpyj/tIjwzLJZ5dEcLSxrYNLAjxR/CL"

Après déchiffrement du paramètre crd nous obtenons la chaine de caractères suivante : {\"Mail\":\"jean.dupont@gmail.com\",\"Password\":\"XXXXXXXXXXXXX\",\"CodeUtilisateur\":\"XXXXXXXXXX\"}

Pour pouvoir récupérer les identifiants de l’utilisateur, il suffira d’utiliser une fonction de décodage de structure **JSON**. 

Il existe 3 cas d’utilisation du web service de vérification :
- <credentials> après déchiffrement ne contient qu’une adresse mail et un code utilisateur: Cela signifie que l’utilisateur vient de s’inscrire sur LPL et que la plateforme vérifie automatiquement si il possède un compte avec la même adresse mail sur la plateforme partenaire. Le partenaire devra donc uniquement rechercher l’adresse mail transmise dans la requête en base de données.
- <credentials> après déchiffrement contient une adresse mail, un mot de passe et le code utilisateur : Dans le cas où l’adresse mail de l’utilisateur sur LPL n’est pas la même que celle utilisée sur une plateforme partenaire, l’utilisateur a la possibilité de lier ses deux comptes en renseignant ses identifiants partenaire depuis ses paramètres de compte LPL. Dans ce cas, le partenaire devra rechercher l’adresse mail transmise dans la requête en base de données mais également s’assurer de la validité du couple adresse mail et mot de passe.
- <credentials> après déchiffrement ne contient qu’un code utilisateur : Dans le cas où l’utilisateur souhaite souscrire un abonnement, il est important de vérifier de nouveau son compte utilisateur lié côté partenaire pour s’assurer qu’il n’a pas souscrit d’abonnement depuis la plateforme partenaire entre temps ou que son abonnement n’a pas expiré ou n’a pas été annulé (pour cause de remboursement par exemple).

#### Paramètres de sortie
| Nom              | Valeur                                           | Description                                                    | Requis |
|------------------|--------------------------------------------------|----------------------------------------------------------------|--------|
| Mail             | String                                           | Mail de l’utilisateur                                          | Oui    |
| CodeUtilisateur  | String                                           | Identifiant utilisateur unique                                 | Oui    |
| TypeAbonnement   | StringString : « mensuel », « annuel »,« autre » | Type de l’abonnement courrant                                  | Non    |
| DateExpiration   | Date : format ISO 8601                           | Date d’expiration de l’abonnement courrant                     | Non    |
| DateSouscription | Date : format ISO 8601                           | Date de souscription de l’abonnement courrant                  | Non    |
| AccountExist     | Booléen                                          | Le compte existe avec l’adresse mail envoyé par LPL            | Oui    |
| PartenaireID     | Int                                              | Identifiant unique du partenaire correspondant délivré par LPL | Oui    |

Structure du flux de réponse (JSON)

Cas n°1 : le compte existe 
```
{	
    "AccountExist" : true,
    "Mail" : "pierre.dupont@gmail.com",
    "CodeUtilisateur" : "e5016836-dfbe-49e1-82d7-b8ac300da6aa",
    "TypeAbonnement" : "mensuel",
    "DateSouscription" : "2015-02-04",
    "DateExpiration" : "2015-03-04",
    "PartenaireID" : 2
}
```

Cas n°2 : le compte n’existe pas
```
{
    "AccountExist" : false,
    "Mail" : "pierre.dupont@gmail.com",
    "CodeUtilisateur" : null,
    "TypeAbonnement" : null,
    "DateSouscription" : null,
    "DateExpiration" : null,
    "PartenaireID" : 2 
}
```

### Web service de création de comptes
