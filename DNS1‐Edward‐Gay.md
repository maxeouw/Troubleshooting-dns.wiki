# Troubleshooting DNS Situation 1

Auteur: Edward Gay
Date: 26/11/2025

## 1. Bug Report

Afin d'identifier le probléme j'ai d'abord testé la résolution DNS depuis le poste du directeur grace à la commande dig. Premierement vers le domaine interne woodytoys.lab:

<img width="805" height="435" alt="image" src="https://github.com/user-attachments/assets/af2ae9b8-30a1-4fd8-b56e-70407770e90b" />

Et ensuite vers le domaine externe www.google.com:

<img width="774" height="472" alt="image" src="https://github.com/user-attachments/assets/7c19778e-fa95-4d50-9aa7-919e8f59ae74" />

Il y'a donc un probléme visible avec le resolver.

## 2. Collecte des symptômes

Comme on peut le voir dans les log du resolver, il semble y avoir un probleme lié à la recursion.

<img width="1617" height="22" alt="image" src="https://github.com/user-attachments/assets/e7b754b5-9131-475b-a4fc-b30fa701d273" />

## 3. Identification du probléme

Lorsque l'on vérifie le fichier de configuration named.conf du résolver, on constate qu'il manque certaines choses. Tout d'abord le range de réseaux autorisé n'est pas le bon, il commence à 192.168.1.0 alors que celui du domaine est à 192.168.0.0. On constate également qu'il manque certaines lignes concerant la recursion, notemment la ligne "recursion yes" Ce qui fait que BIND reste en mode authoritaire uniquement.

<img width="542" height="655" alt="image" src="https://github.com/user-attachments/assets/521ae76a-53d7-4c74-8a3a-d0e2af593729" />

## 4. Solutions proposées

Puisque le fichier named.conf est mal configuré au niveau de allow-query, il faut augmenter le range des ip de allow-recursion, intégrer la ligne "recursion yes" ainsi que les deux lignes "allow-query { any; };" et "allow-query-cache { any; };

<img width="531" height="772" alt="image" src="https://github.com/user-attachments/assets/6c7476c7-321e-419f-8c7e-9d9b70cfc4e6" />

On peut maintenant tester la solution:

<img width="769" height="496" alt="image" src="https://github.com/user-attachments/assets/f28c0107-e952-466f-90cc-352801354ae8" />

