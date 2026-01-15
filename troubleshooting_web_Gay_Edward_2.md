# Troubleshooting web: situation 2

Gay Edward
HE202251

**Usage de l'IA:**

 L'IA à été utilisée ici pour me suggérer de préciser index.html lors de l'entrée de la commande initiale sur le post du directeur.

## Identification du problème:

Une fois avoir démarré apache, nous lancons depuis le poste du directeur les commandes links pour voir si l'on peut joindre les serveurs www.woodytoys.lab et blog.woodytoys.lab. On constate en premier lieu que le serveur www.woodytoys.lab n'est pas joignable avec cette commande.

<img width="543" height="114" alt="image" src="https://github.com/user-attachments/assets/dced36b8-80d5-489f-a8dc-e4ea6b768222" />

## Collecte des symptomes:

Nous lancons en premier lieu une capture wireshark au niveau du poste du directeur apres avoir essayé de joindre www.woodytoys.lab.

<img width="1592" height="324" alt="image" src="https://github.com/user-attachments/assets/378986ec-048e-4d3c-95b5-89a76dcf7926" />

On ne constate ici aucun probléme, le dns renvoie bien vers www.woodytoys.lab.

Apres vérification la page index.html est toujours existante et peut etre accédée via la commande suivante sur le poste du directeur:

<img width="615" height="30" alt="image" src="https://github.com/user-attachments/assets/ffa06f9a-c06d-4f56-8f4d-f0b047896201" />
<img width="560" height="109" alt="image" src="https://github.com/user-attachments/assets/2c5a7be7-0840-4434-916a-c9dea03395ca" />

On déduit donc que le problème vient surement du fichier de config de www.woodytoys.lab

## Résolution du probléme:

En lisant le fichier de configuration de www.woodytoys.lab on constate effectivement qu'il y'a un soucis au niveau de la ligne DirectoryIndex:

<img width="899" height="729" alt="image" src="https://github.com/user-attachments/assets/1c25721b-e4e4-4555-adc1-421cc7deedaa" />

le DirectoryIndex mentionne home.html alors que la page d'acceuil s'appelle index.html.

## Proposition de solutions

Nous pouvons donc changer la ligne directoryIndex et remplacer home.html en index.html:

<img width="864" height="711" alt="image" src="https://github.com/user-attachments/assets/211a45ec-57c6-4bee-abde-2cd63948cade" />

Aprés avoir relancé apache nous constatons que www.woodytoys.lab est maintenant joignable:

<img width="799" height="528" alt="image" src="https://github.com/user-attachments/assets/ab69aa5c-a70b-4400-93a1-967e147e59f4" />

