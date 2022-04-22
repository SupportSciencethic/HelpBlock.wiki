# Blocs

## Capteur Analogique
### Capteur de température

Le capteur de température (Réf. 651 054), se branche sur une entrée analogique (port bleu) de la Plug'Uino® Py

<img src="https://user-images.githubusercontent.com/104063636/164695473-cee8fe6e-34a4-4e05-931c-6f2fbbf71863.png" width="200" height="200">

Le code retourné quand on tire ce bloc permet d'aller lire une valeur sur le port choisi (A0,A1 ...) que le capteur renvoi, traiter la valeur avec une fonction de transfert pour la formater en **°C**, puis la renvoyer à l'application Web.
Bien entendu, ce bloc seul ne renverra qu'une seule valeur.

<img src="https://user-images.githubusercontent.com/104063636/164699575-84831d12-52a1-443f-a844-6ec680bb77a0.png" width="250" height="100">

***
### Capteur de pression -1000hPa/+2000hPa

Le capteur de pression -1000hPa/+2000hPa (Réf 651 055), se branche sur une entrée analogique (port bleu) de la Plug'Uino® Py

<img src="https://user-images.githubusercontent.com/104063636/164701024-f8817578-c200-45f1-85f2-5e653ba4ddc8.png" width="300" height="200">

Le code retourné quand on tire ce bloc permet d'aller lire une valeur sur le port choisi (A0,A1 ...) que le capteur renvoi, traiter la valeur avec une fonction de transfert pour la formater en **hPa**, puis la renvoyer à l'application Web.
Bien entendu, ce bloc seul ne renverra qu'une seule valeur.

<img src="https://user-images.githubusercontent.com/104063636/164701530-85d05434-fde5-47d4-9bd2-43d9acfaab30.png" width="250" height="100">

Il sera nécessaire avant chaque acquisition d'étalonner votre capteur. C'est à dire de lancer l'acquisition d'une valeur à pression atmosphérique. Si l'application ne retourne pas 0 hPa, il faudra lui soustraire la valeur retournée dans la partie du bloc prévue pour. 


***
### Capteur de pression 0hPa/50hPa

Le capteur de pression 0hPa/50hPa (Réf 651 059), se branche sur une entrée analogique (port bleu) de la Plug'Uino® Py

<img src="https://user-images.githubusercontent.com/104063636/164702671-3736965c-7167-4ae3-8fa8-bb2a7908cf0b.png" width="300" height="200">

Le code retourné quand on tire ce bloc permet d'aller lire une valeur sur le port choisi (A0,A1 ...) que le capteur renvoi, traiter la valeur avec une fonction de transfert pour la formater en **hPa**, puis la renvoyer à l'application Web.
Bien entendu, ce bloc seul ne renverra qu'une seule valeur.

<img src="https://user-images.githubusercontent.com/104063636/164702874-4142f01f-6903-4f78-858d-d6971660bb52.png" width="350" height="100">

Il sera nécessaire avant chaque acquisition d'étalonner votre capteur. C'est à dire de lancer l'acquisition d'une valeur à pression atmosphérique. Si l'application ne retourne pas 0 hPa, il faudra lui soustraire la valeur retournée dans la partie du bloc prévue pour. 

***

### Connecteur SATA / banane 0V-5V

Le Connecteur SATA / banane 0V-5V (Réf 651 056), se branche sur une entrée analogique (port bleu) de la Plug'Uino® Py

<img src="https://user-images.githubusercontent.com/104063636/164703136-d82924dd-2f55-4226-aaeb-3b79a0bbae89.png" width="300" height="200">

Le code retourné quand on tire ce bloc permet d'aller lire une valeur sur le port choisi (A0,A1 ...) que le capteur renvoi, traiter la valeur avec une fonction de transfert pour la formater en **Volt**, puis la renvoyer à l'application Web.
Bien entendu, ce bloc seul ne renverra qu'une seule valeur.

<img src="https://user-images.githubusercontent.com/104063636/164703507-f0c99ce3-b360-4a82-8470-d74aa104287e.png" width="350" height="80">


***
## Capteurs Digital

### Télemètre à ulstasons

Le Télemètre à ulstasons (Réf 651 049), se branche sur une entrée digital (port rouge) de la Plug'Uino® Py

<img src="https://user-images.githubusercontent.com/104063636/164706081-8efd4a3c-f890-4c2d-8381-95db21775125.png" width="300" height="200">

Le code retourné quand on tire ce bloc permet d'aller lire une valeur sur le port choisi (D2,D3 ...) que le capteur renvoi, traiter la valeur avec une fonction de transfert pour la formater en **Mètre**, puis la renvoyer à l'application Web.
Bien entendu, ce bloc seul ne renverra qu'une seule valeur.

<img src="https://user-images.githubusercontent.com/104063636/164706448-9cce54c2-66c8-44e4-b2fb-cd3a93d847f6.png" width="350" height="100">

***

## Blocs Acquisitions

### Acquisition Durée définie

L'instruction du bloc Acquisition permet de boucler un capteur.

<img src="https://user-images.githubusercontent.com/104063636/164707833-caf5f483-4955-43e6-b212-659e5554c67c.png" width="350" height="200">

Ici, on demande à la Plug'Uino® Py:
   * Pendant 20 secondes, d'exécuter l'acquisition du télémètre à une fréquence de 100 ms
