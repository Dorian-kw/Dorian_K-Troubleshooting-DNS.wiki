* Nom : Malpica Arana
* Prénom : Maxime
* Matricule : HE202259

# Situation 1
## Collecte des symptômes
Commande : 
* ping 192.168.0.1 : Cette commande nous permet de vérifier la connectivité entre 2 machines. Je l'ai utilisée pour vérifier la connectivité entre "client -1" et le resolver. Je remarque donc bien que ces 2 machines sont connecté entre elles, du moins qu'elles sont en mesure de communiqué correctement.
* dig www.google.com : Cette commande nous permet de vérifier si un serveur DNS fonctionne correctement avec une URL donné en paramètre. Je l'ai utilisé dans le but de vérifier la connectivité avec internet.On peut donc voir que cette commande pose problème.
* Wireshark sur le resolver : Wireshark nous permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Je l'ai utilisé sur le câble menant au resolver pour analyser son traffic, et nous pouvons remarqué que le client n'effectue pas de requête DNS vers le resolver.

![dns situation 1 nnn 1](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/27ae1222-0fa5-4b6e-87e2-1e0d58eca1d0)
![dns situation 1 nnn 2](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/e34d40c6-4cfe-4bfc-909a-8348a19d8351)
![dns situation 1 nnn 3](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/744e5858-3e2e-4be7-a269-76fa1cbd4f51)

## Problème 
Le client arrive a établir une connexion avec le resolver, le soucis est qu'il ne reconnaît pas le resolver en tant que serveur à contacter lors d'une requête DNS. 
Lors d'une requête DNS, l'erreur la plus probable est que le serveur DHCP n'a pas connaissance de l'adresse du resolver en raison d'une mauvaise  configuration.

## Proposition de solution

***Ajout de "option domain-name-servers 192.168.0.1" dans le fichier etc/dhcp/dhcpd.conf du DHCP. Cela permettra au client d'être informer de l'adresse IP a contacté si il souhaite effectué une requête dns.

***dig www.google.com : Cette commande permet de vérifier si un serveur DNS fonctionne correctement avec une URL donné en paramètre. Je l'ai utilisée ici pour que nous vérifions la connectivité avec internet.

***Wireshark : En utilisant wireshark sur le resolver, nous avons pu vérifier que le resolver reçois et réponds aux requêtes DNS



# Situation 2

# Situation 3

