* Prénom : Dorian
* Nom : Kwizera
* Matricule : HE201996
* Classe : 2TL1
* Date : 10-01-24

# Situation 1
## Collecte de symptômes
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

* Ajout de "option domain-name-servers 192.168.0.1" dans le fichier etc/dhcp/dhcpd.conf du DHCP. Cela permettra au client d'être informer de l'adresse IP a contacté si il souhaite effectué une requête dns.

* dig www.google.com : Cette commande permet de vérifier si un serveur DNS fonctionne correctement avec une URL donné en paramètre. Je l'ai utilisée ici pour que nous vérifions la connectivité avec internet.

* Wireshark : En utilisant wireshark sur le resolver, nous avons pu vérifier que le resolver reçois et réponds aux requêtes DNS



# Situation 2

Collecte de symptômes
Commande :
*dig www.google.com : Cette commande nous permet de vérifier si un serveur DNS fonctionne correctement avec une URL donné en paramètre. Je l'ai utilisé dans le but de vérifier la connectivité avec internet. On peut donc voir que cette commande pose problème.
*dig resolver.formation.lab : Cette commande me permet de vérifier la connectivité avec le domaine formation.lab. Nous pouvons voir que le resolver n'arrive pas a résoudre cette requête DNS.
* dig dhcpd.formation.lab : Afin de vérifier que le problème n'est pas lié a une seul adresse, cette commande permet d'effectué une deuxième requête DNS.
* Wireshark sur résolver : Wireshark permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. En analysant le traffic du resolver, nous remarquons qu'il n'arrive pas a résoudre les requêtes DNS pour la zone formation.lab.
![dns 1](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/220543c9-8246-4782-bf9f-22b7cf851cea)
![dns 2](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/b5efe88c-09c7-4b0f-83ea-984a1b7b2595)



## Problème
Le DNS n'arrive tout simplement pas a résoudre les requêtes vers la zone formation.lab, comme ci celle-ci n'existait pas. Cette zone devrait rediriger la requête vers le SOA, qui indiquera quelle adresse IP fournir. L'erreur est donc un manque d'information au niveau du resolver. Cela peut être du a un problème sur la configuration ou une erreur dans le fichier de configuration.

## Solution
Ajout des lignes suivante dans le fichier etc/bind/named.conf du resolver: 
zone "formation.lab." IN { type forward; forwarders { 192.168.0.2; }; forward only; };
zone "0.168.192.in-addr.arpa." IN { type forward; forwarders { 192.168.0.2; }; forward only; };
Cela permet au resolver de savoir quel SOA contacter pour une requête DNS vers la zone formation.lab.

* Test "dig resolver.formation.lab" et "dig dhcpd.formation.lab" pour vérifier si les requêtes DNS pour le domaine formation.lab fonctionnement désormais.
* Wireshark sur resolver : Wireshark nous permet de voir le traffic du resolver et il nous indique qu'il répond bien avec l’IP de serveur resolver de l’intranet.
![dns 3](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/b71537e7-6ef1-42ca-a4cd-97bb9b18389b)
![dns 4](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/36223243-abd1-447d-bcde-e4e313015e39)
![dns 5](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/7ec11ab3-3150-4005-949e-4edab3bbe695)
![dns 6](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/1aae8e7e-7f4d-45d8-a1f0-f43bdc57f6e3)


# Situation 3
## Collecte de symptômes
Commande :
* dig resolver.formation.lab : Cette commande me permet d'effectué une requête dns vers le domaine formation.lab.
* Wireshark sur le résolveur : Wireshark me permet d'analyser les paquets qui sont envoyés entre le client -1 et le resolver.
* Log SOA : Les log du SOA sont utilisé pour trouver le message d'erreur renvoyé au démarrage du service DNS.+
![1](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/ac9536be-5fff-41a5-8349-f18a1e8b4195)


![2](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/623cde9b-c890-46a0-a8b6-2219b8e9061f)
3cfe57)

## Problème
Le SOA semble être incapable de charger la zone formation.lab lors du démarrage du service DNS. LCela peut être du a un problème sur la configuration ou une erreur dans le fichier de configuration.

## ## Solution
Le problème résidait dans le fait que la zone ne se terminait pas par un point, ce qui conduisait le service à ajouter "formation.lab" à la fin de chaque adresse. Pour résoudre cela il faut ajouter un point à la fin du nom de domaine, pour passer par exemple de "soa.formation.lab" à "soa.formation.lab.").
![dans solution 1](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/a8ab7884-7b4a-4239-b2dc-9fd81a9423b0)
![dans solution 2](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/67b5cae1-b1f5-4a0d-9f2f-a2aa0dd31ba8)

![dans solution 3](https://github.com/Dorian-kw/Dorian_K-Troubleshooting-DNS/assets/156319237/2d790c57-a5b4-4514-a93c-6f0d7c98f33c)



