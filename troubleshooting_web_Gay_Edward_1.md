# Troubleshooting web: situation 1

Gay Edward
HE202251

Usages de l'IA:

## Identification du probléme

Une fois le serveur appache démaré, nou essayons de joindre les site web www.woodytoys.lab et blog.woodytoys.lab depuis le poste client. Le site www.woodytoys.lab est joiniable sans probléme mais le blog.woodytoys.lab renvoie vers le site principal et non vers le blog. 

(screen resultat blog.woodytoys)

## Collecte des symptomes

J'effectue la commande netstat -nltpu sur le serveur www pour en savoir plus:

(screen netstat)

On constate que le serveur apache écoute sur le port 80 et le port 8000

Je lance maintenant la commande apache2ctl -S afin de vérifier l'état du serveur apache:

(screen verif apache)

On constate ici que www.woodytoys.lab écoute sur le port 80 mais que blog.woodytoys.lab écoute lui sur le port 8000

On vérifie alors la connexion sur le port 8000 en essayant de joindre le site via le post du directeur via la commande suivante:

<img width="535" height="23" alt="image" src="https://github.com/user-attachments/assets/3c0ec0d4-d098-4a26-bc48-589f46351e8d" />

En spécifiant le port 8000 sur l'url www.woodytoys.lab on accéde bien au blog:

<img width="496" height="111" alt="image" src="https://github.com/user-attachments/assets/7d7f35e4-38fb-4274-82be-be1d405e7279" />

## Description du probléme

On déduit de la collecte des symptomes que le virtual host du serveur blog est configuré sur le port 8000 et non le port 80. On va donc vérifier la configuration du virtual host du serveur blog:

<img width="833" height="725" alt="image" src="https://github.com/user-attachments/assets/2104555b-e53c-4a16-86ae-92c232ed0081" />

On confirme ici que le virtualhost est bien configuré sur le port 8000 

## Proposition de solution

