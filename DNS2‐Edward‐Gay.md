# Troubleshooting DNS Situation 2

Auteur: Edward Gay
Date: 26/11/2025

## 1. Bug Report

Afin de trouver ou se situe le probléme, j'ai premierement réalisé un ping vers le domaine www.google.com ainsi que pour www.woodlytoys.lab.

<img width="928" height="334" alt="2_Ping_google_woody_pasbon" src="https://github.com/user-attachments/assets/bd3fd8c5-c319-4cb9-aaf1-45fe3a7489a8" />

Je constate qu'il n'ya pas de problemes lorsqu'il faut joindre un domaine extérieur mais bien quand il s'agit de joindre le domaine interne woodytoys.lab. J'effectue un dig pour en savoir plus sur la nature du probléme.

<img width="794" height="207" alt="2_dig_woody" src="https://github.com/user-attachments/assets/3d4c1b78-fcb5-4f0e-9750-e2759ded4bb0" />

On constante bien qu'il ya un probléme lié au server SOA de la zone interne.

## 2. Collecte des symptômes

Lorsque l'on effectue la commande netstat -nltpu sur le SOA afin de verifier sur quelles adresses le SOA écoute, on constate qu'il n'écoute que sur l'addresse 127.0.0.1 qui est son addresse de loopback.

<img width="984" height="247" alt="2_netstat_pasBon" src="https://github.com/user-attachments/assets/82a2dc62-31aa-4a67-9983-2f5f2b79b236" />

On effectue également la commande named-checkconf sur le resolver afin de vérifier si il y'a des erreurs dans le fichier de config. On peut constater que le paramatre forward-only est absent.

<img width="1256" height="46" alt="2_checkconf" src="https://github.com/user-attachments/assets/888853a0-64d4-4a28-afd7-52a5cdfd0adf" />

## 3. Identification du probléme

On peut alors vérifier le fichier named.conf du soa et on constate que le parametre listen-on est sur l'addresse 127.0.0.1.

<img width="510" height="495" alt="2_named_soa" src="https://github.com/user-attachments/assets/8f016a7b-b1df-4d4f-bab0-b5a64a8a54ba" />

On véririfie également le fichier named.conf du resolver et pouvons constater l'absence du parametre forward-only

<img width="494" height="630" alt="2_named_resolver_pasbon" src="https://github.com/user-attachments/assets/131c48c3-d11f-4e5e-bff7-
3ba511b30a13" />

## 4. Solutions proposées

Les fichiers named.conf du soa et du resolver doivent etre modifiés. Coté du soa, il faut donc changer le parametre listen-on et le mettre sur { any; }.

<img width="497" height="494" alt="named_soa_corrig‚" src="https://github.com/user-attachments/assets/ab08f9bd-86b5-4996-a608-25eceee7ed71" />

Et pour le resolver, il faut integrer le parametre forward-only pour woodytoys.lab et 0.168.192.in-addr.arpa.

<img width="479" height="677" alt="2_named_resolver_corrig‚" src="https://github.com/user-attachments/assets/e0211e42-9d02-4ae8-aa9a-
43e172a7cc74" />

On peut maintenant tester la solution en faisant un ping vers www.woodytoys.lab:

<img width="798" height="288" alt="2_ping_woodyToys_bon" src="https://github.com/user-attachments/assets/b868f649-4067-42e6-a062-a97fdd7fac95" />
