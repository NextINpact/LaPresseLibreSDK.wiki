## Configuration 

**IMPORTANT**: Pour pouvoir communiquer avec la plateforme La Presse Libre, il est nécessaire de configurer le SDK. À la racine du dossier du SDK de votre choix vous trouverez un fichier nommé « Config(.php,.cs,.js) » : chaque attribut de ce fichier doit être mis à jour avec des valeurs de production. 

Pour obtenir ces valeurs de production, veuillez-vous connecter avec un compte gestionnaire à la plateforme de gestion des partenaires à l’adresse suivante : http://lplbackend.azurewebsites.net/ et vous rendre dans la partie « Gestion des informations partenaires ». Vous y trouverez une section pour télécharger les identifiants au format JSON. 

Si vous ne disposez pas encore d’un compte gestionnaire, veuillez-vous rapprocher de l’administration La Presse Libre.

À noter qu’à tout moment, vous pouvez faire une demande de modification de ces identifiants (pour des raisons de sécurité) à l’administration La Presse Libre. Une fois les codes régénérés, rendez-vous de nouveaux dans la partie « Gestion des informations partenaires » où ils pourront être télécharger. Il sera laissé au développeur le fait de changer ces codes dans le fichier de configuration.


## Routage

**IMPORTANT**: Pour accepter les requêtes venant de la plateforme La Presse Libre, il sera nécessaire de vous vous connecter avec un compte gestionnaire à la plateforme de gestion des partenaires à l’adresse suivante : http://lplbackend.azurewebsites.net/ et vous rendre dans la partie « Gestion des informations partenaires » afin d'y configurer les points de terminaisons de vos trois web-services. 

Pour pouvoir tester le bon fonctionnement de vos web-services, rendez-vous sur l’environnement de test à l’adresse suivante : http://sandboxlpl.azurewebsites.net/


## Inscription à La Presse Libre depuis une plateforme partenaire

Cette fonctionnalité a pour but de faciliter l’inscription de vos utilisateurs historiques à la plateforme La Presse Libre depuis votre plateforme. Son fonctionnement est basique : à partir des informations de compte de l’utilisateur (son Email et son Identifiant utilisateur), une Url est générée sous la forme suivante : 
`https://lapresselibre.fr/inscription-partenaire?user=<infos>&partId=<partId>`

L’URL sera donc composée de deux paramètres, le premier « user » contiendra les informations relatives à l’utilisateur, le second « partId » permettra d’identifier la plateforme partenaire de provenance. 
Pour des raisons de sécurité des informations utilisateurs, les données seront chiffrées à l’aide d’**AES256 puis encodés en base64**.
