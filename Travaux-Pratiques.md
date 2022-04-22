# Blocs

##  TP Vitesse du son
###  Introduction
Ce TP permet de calculer la vitesse du son grâce au télémètre à ultrasons. 

<img src="https://user-images.githubusercontent.com/104063636/164706081-8efd4a3c-f890-4c2d-8381-95db21775125.png" width="300" height="200">
<img src="https://user-images.githubusercontent.com/104063636/164715496-9c776a27-27c6-4036-a2b2-1735830e840c.png" width="300" height="200">

Le montage permet de retourner la vitesse que met l'onde pour faire un aller-retour de l'émetteur jusqu'au récepteur.

### Utilisation
Lorsque l'on dépose le bloc, on choisi le port sur lequel est branché le télémètre,

<img src="https://user-images.githubusercontent.com/104063636/164716101-5c1ba4bb-c02e-44de-bfb2-4ac74d8b0817.png" width="300" height="200">

L'onglet "Entrée Clavier" sera utile dans ce TP afin de pouvoir entrée la valeur de la distance

![image](https://user-images.githubusercontent.com/104063636/164716699-9d2fca89-7dc9-4953-9bcf-15efc4bafe55.png)

Lorsque les fenêtres qui vous intéressent sont ouvertes, il suffit de lancer le programme, puis de rentrée les valeurs de la distance dans l'onglet prévu pour: 

![image](https://user-images.githubusercontent.com/104063636/164717499-4586ffdd-87df-4f57-b4c5-6c53163e5b12.png)

La valeur de retour est affichée sur le graphique ainsi que sur l'afficheur "Gros Chiffre"

***

##  TP loi de Mariotte
###  Introduction
Ce TP permet de faire la relation entre le volume et la pression. Il permet de voir que, le volume occupé par une certaine quantité de gaz est inversement proportionnel à sa pression

<img src="https://user-images.githubusercontent.com/104063636/164701024-f8817578-c200-45f1-85f2-5e653ba4ddc8.png" width="300" height="200">
<img src="https://user-images.githubusercontent.com/104063636/164728021-3e5f6dbc-9cd1-432b-a72f-70740a941326.png" width="300" height="200">

### Utilisation

Lorsque l'on dépose le bloc, on choisi le port sur lequel est branché le capteur,

![image](https://user-images.githubusercontent.com/104063636/164729201-fc39250e-43e5-432a-ad63-4dbe452cc1eb.png)

On choisi son étalonnage (Conseil: Faire une mesure seule avec le bloc "Capteur pression -1000/+2000hPa" avant afin de pouvoir mettre son étalonnage).

L'onglet "Entrée Clavier" sera utile dans ce TP afin de pouvoir entrée la valeur de la pression

![image](https://user-images.githubusercontent.com/104063636/164716699-9d2fca89-7dc9-4953-9bcf-15efc4bafe55.png)

Lorsque les fenêtres qui vous intéressent sont ouvertes, il suffit de lancer le programme, puis de rentrée les valeurs de la distance dans l'onglet prévu pour :

![image](https://user-images.githubusercontent.com/104063636/164730549-4991c760-af22-4bde-8935-4bbe7be94a8d.png)

La valeur de retour est affichée sur le graphique ainsi que sur l'afficheur "Gros Chiffre"


***
## TP loi hydrostatique
### Introduction
Ce TP permet de faire la relation entre la pression et la profondeur. La pression augmente avec la profondeur.

<img src="https://user-images.githubusercontent.com/104063636/164731506-30f3d366-393b-4cb5-82fa-fab3fbd6589c.png" width="300" height="200">
<img src="https://user-images.githubusercontent.com/104063636/164731570-4c4ac037-4baf-45d9-b232-1edf10bb1422.png" width="200" height="300">

### Fonctionnement 
Lorsque l'on dépose le bloc, on choisi le port sur lequel est branché le capteur

![image](https://user-images.githubusercontent.com/104063636/164736602-2e4e5001-9922-475e-9bca-f78c02894ae7.png)

On choisi son étalonnage (Conseil: Faire une mesure seule avec le bloc "Capteur pression 0-50hPa" avant afin de pouvoir mettre son étalonnage).

L'onglet "Entrée Clavier" sera utile dans ce TP afin de pouvoir entrée la valeur de la pression

![image](https://user-images.githubusercontent.com/104063636/164716699-9d2fca89-7dc9-4953-9bcf-15efc4bafe55.png)

Lorsque les fenêtres qui vous intéressent sont ouvertes, il suffit de lancer le programme, puis de rentrée les valeurs de la distance dans l'onglet prévu pour :

![image](https://user-images.githubusercontent.com/104063636/164737157-5b1f7473-529a-4aff-8411-a165e3763298.png)


La valeur de retour est affichée sur le graphique ainsi que sur l'afficheur "Gros Chiffre"

***

## TP Générateur de fréquences sur sortie audio
### Fonctionnement
Ce TP permet de produire un son à l'aide d'une fréquence, en sortie sur deux types de modules:
  * Connecteur SATA / jack : 

<img src="https://user-images.githubusercontent.com/104063636/164737925-2dabf3a9-414a-472b-b928-a20d3736933e.png" width="300" height="200">
<img src="https://user-images.githubusercontent.com/104063636/164737949-14b52965-f32d-4fe0-a7d7-4ca07167826a.png" width="300" height="200">

  * Haut-parleur amplifié

<img src="https://user-images.githubusercontent.com/104063636/164738279-211b108a-9cd8-4a88-a17e-4f03d27d5a54.png" width="300" height="200">

Ces deux modules se connectent sur les port D1,D2.... (Port rouge)

### Utilisation

Lorsque l'on dépose le bloc, on choisi le port sur lequel est branché la sortie audio,

![image](https://user-images.githubusercontent.com/104063636/164738847-b554eedd-4ee6-47a5-bd57-2b1bb58822c1.png)

Ce bloc n'est pas bloquant, c'est à dire qu'il peut s'inclure dans n'importe quel code non bloquant.
Exemple ci-dessous:

![image](https://user-images.githubusercontent.com/104063636/164739495-cc8f8e89-24fc-430e-9cbe-72e71744b0fb.png)

_Ici, on définie une variable "compteur" à 0. Pendant 10 fois, on incrémente de 1 la variable, Si "compteur" est égale à 5, on envoie sur la sortie audio une fréquence égale à 20Hz afin de produire un son._


***

## TP Générateur de fréquences multiple sur sortie audio
### Fonctionnement
Ce TP permet de produire une mélodie à l'aide de notes prédéfinie, en sortie sur deux types de modules:
  * Connecteur SATA / jack : 

<img src="https://user-images.githubusercontent.com/104063636/164737925-2dabf3a9-414a-472b-b928-a20d3736933e.png" width="300" height="200">
<img src="https://user-images.githubusercontent.com/104063636/164737949-14b52965-f32d-4fe0-a7d7-4ca07167826a.png" width="300" height="200">

  * Haut-parleur amplifié

<img src="https://user-images.githubusercontent.com/104063636/164738279-211b108a-9cd8-4a88-a17e-4f03d27d5a54.png" width="300" height="200">

Ces deux modules se connectent sur les port D1,D2.... (Port rouge)

### Utilisation

Lorsque l'on dépose le bloc, on choisi le port sur lequel est branché la sortie audio,

![image](https://user-images.githubusercontent.com/104063636/164741995-8e8bb64f-ad9b-4501-a7f1-a0722fc742d4.png)

Le tempo (battement par minutes) est modifiable ainsi que le nombre de répétition de la mélodie.

Ce bloc n'est pas bloquant, c'est à dire qu'il peut s'inclure dans n'importe quel code non bloquant.
Exemple ci-dessous:

![image](https://user-images.githubusercontent.com/104063636/164742494-0f71398e-77d3-4992-86fa-aa2238a8bdc1.png)

_Ici, on définie une variable "compteur" à 0. Pendant 10 fois, on incrémente de 1 la variable, Si "compteur" est égale à 5, on envoie sur la sortie audio une mélodie composée de différentes notes égale à une fréquence dans la librairie._

***

## TP Radar de recul
### Fonctionnement
Ce TP permet de simuler, avec les modules Plug'Uino®, un radar de recule.
Il utilise les deux modules suivant:
  * Le Télémètre :

<img src="https://user-images.githubusercontent.com/104063636/164706081-8efd4a3c-f890-4c2d-8381-95db21775125.png" width="300" height="200">

  * L'une des deux sorties audio :  

<img src="https://user-images.githubusercontent.com/104063636/164737925-2dabf3a9-414a-472b-b928-a20d3736933e.png" width="300" height="200">
<img src="https://user-images.githubusercontent.com/104063636/164738279-211b108a-9cd8-4a88-a17e-4f03d27d5a54.png" width="300" height="200">

Lorsqu'on se rapproche à 20 centimètres, et de plus en plus près, la période d'exécution se réduit et le son est de plus en plus rapide.
 
### Utilisation
Lorsque l'on dépose le bloc, on choisi le port sur lequel est branché la sortie audio, ainsi que le télémètre.

![image](https://user-images.githubusercontent.com/104063636/164743932-ca87b832-c1b0-46bc-8c40-ef4922967aaf.png)

Une fois lancé, le télémètre envoie sa valeur à l'application pour visualiser la distance. 

<img src="https://user-images.githubusercontent.com/104063636/164744549-b87d26ba-6797-41a4-bc6e-ca10a3932ea4.png" width="400" height="200">


***

