### Généralité
Exemple d’url reçu par le partenaire 

https://{url}?lpluser=QILPRNYciR/IIGAW5oPTGfFmFLAnQxK4b+MUsYDag6Kpbr0ojXoASQv8wjj6fc

Exemple d’url de retour LPL 

https://beta.lapresselibre.fr/manage/link-result?lpl=syC5SnQugMsW4A0FKydq0bh3UwIGwtg8WdxZj6LD4hOZLHiJ2gOZoAeLuj8TeEmLs3Z4/LAl6P5/HI3be4t3AQ==&part=4

Voici les valeurs possible pour le statut
- 1 = ok
- 2 = erreur
- 3 = compte LPL déjà lié 

### Process
Le partenaire devra fournir une url de redirection à La Presse Libre qui sera déclenchée lorsque l'utilisateur fera une demande de liaison de compte. 

Lors d'une demande de liaison de compte le partenaire recevra l'url suivante :

https://{url}?lpluser=QILPRNYciR/IIGAW5oPTGfFmFLAnQxK4b+MUsYDag6Kpbr0ojXoASQv8wjj6fc

Le paramètre "lpluser" représente l'ID LPL de l'utilisateur qui souhaite lier son compte. 
Il est chiffré en AES256 puis codé en base64 en reprenant la méthode de chiffrement utilisée pour les web services.

Cette url de redirection devra mener vers une page permettant à l'utilisateur de saisir ses identifiants. Ainsi le partenaire pourra récupérer l'ensemble des informations nécessaires à la liaison du compte : l'ID LPL déchiffré à l'aide de la clès AES fournie par LPL, l'adresse mail et le mot de passe utilisateur.

Le partenaire devra ensuite vérifier les identifiants utilisateur. Il devra également vérifier que l'id utilisateur reçu n'est pas déjà présent en base pour éviter les conflits entre comptes utilisateurs.

En cas de conflit, le partenaire devra rediriger l'utilisateur vers l'url fournie par LPL avec les paramètres :

- "lpl" : composé de l'ID LPL et du statut (dont la valeur sera "3" dans ce cas-là) 

Exemple : { Guid: xxxx, statut: 1 } 

Ce paramètre sera ensuite chiffré en AES puis codé en base64 


- "part" : qui représente le code du partenaire

Si l'ID LPL reçu n'est pas déjà présent, le partenaire devra rechercher le compte utilisateur pour y rattacher L'ID LPL.

Pour finir le partenaire devra rediriger l'utilisateur vers l'url fournie par LPL avec les paramètres "lpl" (dont la valeur du statut sera "1" en cas de réussite ou "2" en cas d'erreur) et "part".

L'utilisateur sera ensuite redirigé vers la page de gestion de compte LPL avec son compte lié en cas de réussite ou une erreur en cas d'échec.

