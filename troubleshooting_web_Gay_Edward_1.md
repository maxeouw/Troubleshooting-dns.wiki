# Troubleshooting web: situation 1

Gay Edward
HE202251

**Usages de l'IA:** 

l'IA à été utilisée ici comme piste de démarrage, en me suggérant de regarder toute anomalies présentes aprés entrée de la commande apache2ctl -S.

## Identification du problème

Une fois le serveur appache démarré, nous essayons de joindre les site web www.woodytoys.lab et blog.woodytoys.lab depuis le poste client. Le site www.woodytoys.lab est joiniable sans problème mais le blog.woodytoys.lab renvoie vers le site principal et non vers le blog. 

<img width="479" height="102" alt="image" src="https://github.com/user-attachments/assets/dc2d17a5-6639-45c9-b013-4ec11efa09bf" />

## Collecte des symptomes

J'effectue la commande netstat -nltpu sur le serveur www pour en savoir plus:

<img width="973" height="112" alt="netstat_initial" src="https://github.com/user-attachments/assets/3688b12e-0173-4228-8343-6ea82ee873dd" />

On constate que le serveur apache écoute sur le port 80 et le port 8000

Je lance maintenant la commande apache2ctl -S afin de vérifier l'état du serveur apache:

<img width="972" height="331" alt="verif_apache_1" src="https://github.com/user-attachments/assets/136d3a07-a7a4-48ae-985c-97afbbf8d4c5" />

On constate ici que www.woodytoys.lab écoute sur le port 80 mais que blog.woodytoys.lab écoute lui sur le port 8000

On vérifie alors la connexion sur le port 8000 en essayant de joindre le site via le poste du directeur via la commande suivante:

<img width="535" height="23" alt="image" src="https://github.com/user-attachments/assets/3c0ec0d4-d098-4a26-bc48-589f46351e8d" />

En spécifiant le port 8000 sur l'url www.woodytoys.lab on accéde bien au blog:

<img width="496" height="111" alt="image" src="https://github.com/user-attachments/assets/7d7f35e4-38fb-4274-82be-be1d405e7279" />

## Description du problème

On déduit de la collecte des symptomes que le virtual host du serveur blog est configuré sur le port 8000 et non le port 80. On va donc vérifier la configuration du virtual host du serveur blog:

<img width="833" height="725" alt="image" src="https://github.com/user-attachments/assets/2104555b-e53c-4a16-86ae-92c232ed0081" />

On confirme ici que le virtualhost est bien configuré sur le port 8000 

## Solutions proposées

On remplace donc le port 8000 par le port 80 dans le fichier de config du serveur blog:

<img width="185" height="26" alt="image" src="https://github.com/user-attachments/assets/85b41b2f-6cee-46b3-8dc3-fb9bf7fa0498" />

Aprés avoir effectué les modifications, je redémarre le serveur apache et vérifie que le serveur blog est joiniable depuis le poste du directeur:

<img width="487" height="100" alt="image" src="https://github.com/user-attachments/assets/1540ad1f-dcc4-4771-8760-58972e7d1b2b" />

