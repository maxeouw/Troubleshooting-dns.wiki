# Troubleshooting DNS Situation 3

Auteur: Edward Gay
Date: 27/11/2025

## 1. Bug Report

Afin de trouver ou se situe le probléme, j'ai premierement réalisé un ping vers le domaine www.google.com ainsi que pour www.woodlytoys.lab.

<img width="937" height="293" alt="image" src="https://github.com/user-attachments/assets/d6d6d18d-6b13-4a2d-b537-6f84a07d6184" />

Je constate qu'il n'y a pas de problemes lorsqu'il faut joindre un domaine extérieur mais bien quand il s'agit de joindre le domaine interne woodytoys.lab. J'effectue un dig pour en savoir plus sur la nature du probléme.

Le server SOA à l'air de fonctionner correctement mais le domaine woodytoys.lab n'est pas atteignable.

## 2. Collecte des symptômes

J'effectue alors une capture wireshark sur le lien entre le switch et le résolver lors d'un ping vers woodytoys.lab

<img width="1592" height="139" alt="image" src="https://github.com/user-attachments/assets/966308c0-5cb1-4745-b901-4f3fe2c52b67" />

Je regarde également le named.conf du resolver

## 3. Identification du probléme

Sur la trace on constate que le nom de la zone www.woodytoys.lab n'est pas reconnu, lorsque l'on regarde le named.conf du resolver, on constate que les zones woodytoys.lab ne sont pas mensionnée, elles ne peuvent donc pas etre forwardée vers le SOA.

<img width="484" height="409" alt="image" src="https://github.com/user-attachments/assets/85c8245f-b3df-4cd6-9aff-933d130cd8c4" />

## 4. Solutions proposées

Il faut donc rajouter les zones woodytoys.lab au fichier named.conf du resolver.

<img width="492" height="537" alt="image" src="https://github.com/user-attachments/assets/07f88084-95d4-4fe0-b334-98d89aaeb4b4" />

On peut maintenant tester la solution en faisant un ping vers www.woodytoys.lab:

<img width="749" height="286" alt="image" src="https://github.com/user-attachments/assets/1af30f68-7b6f-4d40-854f-d69f3f619d16" />