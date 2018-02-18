# Configuration de système

Le système se configure de la manière suivante:

* indiquer le rayon de la roue du vélo en cm :  (_sera bientôt modifié_)

```C++
const float diametreRoue = 31.85;
```
* indiquer le temps d'une boucle de comptage de tour de roue afin de déterminer la vitesse du vélo : 
```C++
const unsigned int timerValue = 5000;
```
* indiquer le temps au bout duquel le vélo sera considéré à l'arrêt si aucun aimant n'a été détecté : 
```C++
timer tempsFrein(2000); 
```