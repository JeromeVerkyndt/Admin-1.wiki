# Situation 1

## Collecte des symptômes

## Description du problème

## Proposition de solution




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

1. nslookup 192.168.0.4 192.168.0.2 ⇒ Donne bien le nom de domaine du serveur (parcontre la zone revers fonctionne bien, car on arrive à avoir le nom de domaine avec l’ip)

Sur le serveur SOA:

1. il y a une erreur dans le fichier zone formation.lab, on voit un nom de serveur “soa.formation.lab.formation.lab", il y a donc une erreur dans la configuration du fichier zone “formation.lab ".



## Description du problème

On peut déduire après ces tests que vu que le serveur fonctionne bien et est bien connecté et que la zone reverse fonctionne bien, le problème vient donc de la configuration de la zone “formation.lab” et le named-checkzone nous le confirme.

## Proposition de solution

Pour résoudre ce problème, il faut corriger la configuration du fichier zone “formation.lab”

Voilà les commandes à effectuer sur le serveur SOA:

1. nano /etc/bind/formation.lab

On voit que dans le fichier de configuration, il y a un problème à la ligne.



Elle doit être changée par ça pour éviter la répétition comme on l'a vu dans l’erreur du fichier.




1. Après, on peut sauvegarder les modifications et relancer le serveur avec
named -g

1. On peut ensuite faire les tests suivants sur la machine “Client-1” et on voit que tout marche correctement maintenant et que le serveur est joignable via son nom de dommaine.
