# Situation 1

## Collecte des symptômes

Symptôme : L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau. 

Pour trouver la source du problème, je fais les tests suivants sur la machine “Client-1”:

ping www.google.com ⇒ le ping ne marche pas

ping 8.8.8.8 ⇒ le ping marche donc le réseau est bien connecter a internet

![IMG_7782](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/496a03e6-5f3a-4bb2-93d0-f8d17e9466b2)

dig @192.168.0.1 www.google.com ⇒ la commande marche donc le résolver fonctionne bien

![IMG_7781](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/b607e7a1-a006-42b5-bce3-1fb2eede2cd7)

dig www.google.com ⇒ ne marche pas mais comme la commande d'avant a fonctionner c'est que le problème ne viens pas du résolver.

![IMG_7783](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/a83cd0cd-cbe7-46da-9ace-b3739a23b151)

## Description du problème

Le réseau est bien connecté à internet et le résolver du réseau fonctionne bien, car quand on fait une demande pour le domaine www.google.com au résolver ça fonctionne. Enfaite quand on essaie de faire une requête sur www.google.com sans spécifier le résolver ça ne marche pas. Ce qui veut dire que le serveur DHCP n'a pas attribué ou a attribué un mauvais serveur DNS à la machine Client. Donc le problème vient de la configuration du DHCP.

## Proposition de solution

Pour régler le problème il faut donc modifier la configuration du DHCP.
voici les commandes a faire dans le serveur DHCP:

1. service isc-dhcp-server stop ⇒ pour stoper le serveur

1. nano /etc/dhcp/dhcpd.conf ⇒ ouvre la configuration du serveur DHCP et on voit qu'il manque l'address du resolver dans la configuration

![IMG_7784](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/5754fa3d-3b76-4a39-9cc6-62d62a17a180)

Donc on ajoute le resolver a la config du DHCP

![IMG_7785](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/67e425b5-c6b0-40cb-b5c1-5848c0efaa18)


1. service isc-dhcp-server start ⇒ on relance le DHCP


1. On fais une nouvel demande DHCP avec dhclient pour récupérer les modification effectuer sur le DHCP (ici l'ip du résolver). On fait un dig www.google.com ⇒ on voit que la machine connais l'ip du résolver et qu'elle peut se connecter a internet via des noms de domaine.


![IMG_7786](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/171c22e1-0677-4231-b230-4e814013179c)



# Situation 2
## Collecte des symptômes

Symptôme : L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.

Pour trouver la source du problème, je fais les tests suivants sur la machine “Client-1”:

1. ping 192.168.0.4 ⇒ le ping fonctionne (donc le site est bien connecté au réseau et fonctionne )

1. ping www.formation.lab ⇒ me renvoie nom hors service (ce qui confirme que le site est bien inaccessible en utilisant son nom de domaine)

1. nslookup www.formation.lab ⇒ interroge bien le resolver mais renvoi “NXDOMAIN” ce qui veut dire que le domaine n’est pas trouver (confirme encore une fois qu’il y a une erreur dans l’assignation des noms de domaine, mais il faut savoir si le problème vient du résolveur ou du SOA)

![IMG_7745](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/a882aff0-da70-4c39-ad4b-180c92ea8f89)


1. nslookup www.formation.lab 192.168.0.2 ⇒ En interrogeant le serveur SOA par contre, on arrive à avoir l’adresse ip du site, ce qui veut dire que le SOA est bien configuré et que les noms de domaine sont bien assignés à leur ip.

![IMG_7746](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/7a21701b-f7c0-4086-ac1b-9117f75530b1)


## Description du problème

Après ces tests, on peut en conclure que le serveur www.formation.lab fonctionne et que le SOA fonctionne correctement, donc le problème vient du résolveur qui ne parvient pas à transiter les requêtes concernant la zone formation.lab au serveur SOA.

## Proposition de solution

Pour régler ce problème, il faut modifier la configuration du resolver.(changer la configuration du fichier named.conf pour qu’il transite les requêtes de la zone formation.lab).

Voilà les commandes à faire sur le resolver:

1. service named stop

1. nano /etc/bind/named.conf

1. Il faut ajouter les lignes suivantes dans le fichier de configuration :

![Sans titre](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/a791a032-ce02-4bff-9b7f-d17b0b5379c9)

1. named -g 

1. Ensuite, on fait les commandes suivantes sur la machine client pour voir si maintenant le serveur est joignable depuis le poste “Client-1

![IMG_7747](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/330998ce-1e6c-4623-9af8-bd3f8e3191d1)


# Situation 3

## Collecte des symptômes

Symptôme : Comme pour la situation 2, l'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.

Pour trouver la source du problème, je fais les tests suivant sur la machine “Client-1”:

1. ping 192.168.0.4 ⇒ connexion possible avec les site www.formation.lab(Le server fonctionne bien)

1. nslookup www.formation.lab 192.168.0.2 ⇒ n’arrive pas à avoir l’ip du site et même chose pour le soa, le dhcp etc. (il y a un problème avec les noms de domaine du serveur)

![ ](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/f86944c1-edd8-4cd2-8c59-0b14327b96de)


1. nslookup 192.168.0.4 192.168.0.2 ⇒ Donne bien le nom de domaine du serveur (parcontre la zone revers fonctionne bien, car on arrive à avoir le nom de domaine avec l’ip)

![IMG_7755](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/11a102cf-0b31-4d29-a6c5-67a6b9aaee43)


Sur le serveur SOA:

1. il y a une erreur dans le fichier zone formation.lab, on voit un nom de serveur “soa.formation.lab.formation.lab", il y a donc une erreur dans la configuration du fichier zone “formation.lab ".

![IMG_7756](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/feec56c9-30ba-4b29-aa48-7463bd3ec1b2)


## Description du problème

On peut déduire après ces tests que vu que le serveur fonctionne bien et est bien connecté et que la zone reverse fonctionne bien, le problème vient donc de la configuration de la zone “formation.lab” et le named-checkzone nous le confirme.

## Proposition de solution

Pour résoudre ce problème, il faut corriger la configuration du fichier zone “formation.lab”

Voilà les commandes à effectuer sur le serveur SOA:

1. nano /etc/bind/formation.lab

![IMG_7766](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/3d22c254-a8c4-47c7-b504-f8a42f0ca3c7)

On voit que dans le fichier de configuration, il y a un problème à la ligne.

* @      IN      NS      soa.formation.lab    

Elle doit être changée par ça pour éviter la répétition comme on l'a vu dans l’erreur du fichier.

* @      IN      NS      soa

On peut voir après ce changement qu'il n'y a plus d'erreur dans le fichier zone.

![IMG_7757](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/7bccc191-41b5-450c-853c-0e5b25a74fbc)

1. Après, on peut sauvegarder les modifications et relancer le serveur avec
named -g

1. On peut ensuite faire les tests suivants sur la machine “Client-1” et on voit que tout marche correctement maintenant et que le serveur est joignable via son nom de dommaine.

![IMG_7761](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/88e9b34d-0775-4813-8dcf-a7681ea11f58)


![IMG_7759](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/68031303-24e7-45f5-b862-150212e253f9)
