Spéculation d'application: skill tracker

Description:
Skill tracker est une application 
Utilisateur non connecté:
-lien "s'inscrire" pour etre redirigé vers une page d'inscription (pas de compte):
-lien "se connecté" pour être redirigé vers une page de connexion (compte déjà existant )

![image](https://github.com/user-attachments/assets/95d0147d-901c-41a4-865d-5fafa08364b9)

Page d'inscription:
-Champ nom (obligatoire)
-Champ nom de famille (obligatoire)
-Champ adressse email (obligatoire)
-Champ mot de passe ( obligatoire)
-champ confirmer mot (obligatoire)

![image](https://github.com/user-attachments/assets/bf332e23-aa67-4784-b8f7-ff345310812b)

Si les champs obligatoires ne sont pas remplis envoyer un message d'erreur sur le champs vide
Si les deux mots de passes ne correspondent pas, envoyer un message d'erreur

![image](https://github.com/user-attachments/assets/8fba6ac9-c14b-43a5-8c89-31bc46e38fbc)

Page de connexion:
-champ adresse email
-champ mot de passe 

L'inscription et la connexion doit faire l'objet d'un appel d'une route `POST \user` pour créer un utilisateur

Page d’accueil:
-Nom prénom d’utilisateur
- un titre :”Vos objectifs en cours”: Progression des objectifs en cours avec le temps restant avec une progress bar pour suivre l'avancement des objectifs en cour.


![image](https://github.com/user-attachments/assets/e62218e0-4630-427c-9727-492dbcc96ccf)

Pages des compétences:
-Chaque compétences affiche le niveau de l'utilisateur . En cliquant sur une compétence l'utilisateur a accès a des objectifs

![image](https://github.com/user-attachments/assets/e2ccbd00-93ce-478c-8c79-fb5e12ddc0ce)




Pages objectif:

![image](https://github.com/user-attachments/assets/26df8857-9e88-4de5-b53c-3051e94d7b69)





# Routes
`POST /user`: `{"id": 1234, "name": "Bob", "email": "user@gmail.com}`

**Description :** Cette route permet de créer un nouvel utilisateur. Le corps de la requête doit inclure un identifiant (id), un nom (name), et un email (email).


`GET /user`: `{"name": "Bob", "email" : "user@gmail.com" }`

**Description :** Cette route permet de récupérer les informations de l'utilisateur actuellement connecté. Le système renverra le nom et l'email de l'utilisateur.


 `POST /skills`:` {"name" :"NodeJs", "level":"novice"}`

**Description**: Ajoute une nouvelle compétence pour un utilisateur. Le corps de la requête doit inclure le nom de la compétence (`name`) et son niveau (`level`).


`GET /skills`: ` {"name" :"NodeJs", "level":"novice"}`

 ** Description : ** Récupère les compétences existantes pour un utilisateur. La réponse inclut le nom de la compétence et son niveau


`PUT /skills` : `{"name" :"NodeJs", "level":"novice"}`

**Description** :Met à jour une compétence existante. Il est possible de modifier le nom ou le niveau de la compétence via cette route.  


`DELETE /skills`: `{"name" :"NodeJs", "level":"novice"}`

**Description :** Supprime une compétence d'un utilisateur. L'ID de la compétence à supprimer doit être fourni dans l'URL de la requête.  


`POST /goals`:`{"name": "démarrer un serveur", "Progression": 55%}`

** Description :** Ajoute un nouvel objectif à une compétence. Le corps de la requête inclut le nom de l'objectif (`name`) et la progression actuelle (`progression`).  

 
`GET /goals`:`{"name": "démarrer un serveur", "Progression": 55%}`

**  Description :** Récupère les objectifs planifiés pour une compétence, ainsi que leur niveau de progression.
  
   
`PUT /goals`:`{"name": "démarrer un serveur", "Progression": 100%}`

**  Description :** Met à jour la progression d'un objectif. Cette route permet de marquer un objectif comme atteint en mettant à jour la progression à 100%.  
