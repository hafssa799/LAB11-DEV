# Lab 11 — Localisation d’un smartphone et envoi des coordonnées vers un serveur distant


## Description du projet

- Ce projet consiste à créer une application permettant de récupérer la position GPS d’un smartphone (latitude et longitude) et de l’envoyer vers un serveur distant afin de les stocker dans une base de données MySQL.

## Technologies utilisées

- Android (Java )
  
- PHP (serveur backend)
  
- MySQL (base de données)
  
- phpMyAdmin
  
### Étape 1 — Créer la base de données

- Nom de la base de données : localisation
  
<img width="877" height="336" alt="image" src="https://github.com/user-attachments/assets/64f5cba9-1344-4b3b-9eb9-b90be63f5d0a" />

### Étape 2 — Créer la table position

<img width="349" height="170" alt="image" src="https://github.com/user-attachments/assets/bafc0611-ce71-477c-b217-f8cf97fec742" />

Exemple d’insertion :

<img width="835" height="319" alt="image" src="https://github.com/user-attachments/assets/f6723461-36e4-4df2-bad4-b64a5baa48bd" />

### Étape 3 — Organiser l’arborescence du projet

<img width="280" height="266" alt="image" src="https://github.com/user-attachments/assets/1bde4286-bbdd-49a8-934d-3be70d95afca" />

### Étape 4 — Créer la classe métier Position



### Étape 5 — Créer la classe Connexion


<img width="514" height="404" alt="image" src="https://github.com/user-attachments/assets/1b55be86-f6a7-4e03-b440-b1eefe4aa2ec" />


### Étape 6 — Créer l’interface IDao


<img width="260" height="173" alt="image" src="https://github.com/user-attachments/assets/f780016b-1fc7-449a-a88a-79ee832bca8c" />


### Étape 7 — Créer le service PositionService


<img width="395" height="433" alt="image" src="https://github.com/user-attachments/assets/6d23fac7-fa16-4efa-bf6e-f8e3176082a3" />


### Étape 8 — Créer le script createPosition.php


<img width="388" height="305" alt="image" src="https://github.com/user-attachments/assets/ee7f3acb-ed94-4523-a835-e43c8cdfea30" />


### Test de l’API

<img width="340" height="62" alt="image" src="https://github.com/user-attachments/assets/484c302f-7418-4a8e-80b6-1a887a45a47f" />

- Vérifie :
  
<img width="694" height="181" alt="image" src="https://github.com/user-attachments/assets/106c40b5-d28f-4a8b-94e6-d621ec60d48d" />

### ÉTAPE 9 — Créer le projet Android

<img width="667" height="429" alt="image" src="https://github.com/user-attachments/assets/4dec77e0-eaee-416c-a5ee-25a14342cd04" />

### ÉTAPE 10 — Ajouter les permissions

<img width="734" height="472" alt="image" src="https://github.com/user-attachments/assets/73ce9375-f648-4016-b378-4f8395e37f6d" />

### ÉTAPE 11 — Ajouter Volley

<img width="413" height="188" alt="image" src="https://github.com/user-attachments/assets/04494c01-89b8-4cba-8806-4e13db851c08" />

### ÉTAPE 12 — Strings.xml

<img width="394" height="83" alt="image" src="https://github.com/user-attachments/assets/ad1ea3fc-7b18-4d57-b65a-2f01f5a263f4" />

### ÉTAPE 13 — Interface

<img width="526" height="274" alt="image" src="https://github.com/user-attachments/assets/864b70ee-0ea5-4c64-a314-ee72db6ba6e9" />

### ÉTAPE 14 - 15 — IMPORTANT AVANT CODE JAVA & Lancer l’application

<img width="489" height="54" alt="image" src="https://github.com/user-attachments/assets/0bc76b30-6fd2-4a26-8ec3-b3a7b2f090d7" />

<img width="557" height="382" alt="image" src="https://github.com/user-attachments/assets/18fba3de-36ad-428c-95c6-36d85f510955" />

<img width="220" height="368" alt="image" src="https://github.com/user-attachments/assets/b22a5e69-38ab-40ec-8e97-034573d1dfb8" />

<img width="161" height="311" alt="image" src="https://github.com/user-attachments/assets/9c68ccb6-e5b2-4b3b-be0d-16e801ed11b6" />



