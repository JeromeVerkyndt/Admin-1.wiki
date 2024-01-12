# Situation 1

## Collecte des symptômes
la situation: Le site web interne de l'entreprise qui vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?

* Pour commencer je lance une cpture wireshark sur la machine client-1 et je tape dans la machine client-1 "links http://www.formation.lab".
* On voit dans wireshark que le resolver fonctionne bien car récupère bien l'address du serveur(trame 65 à 68)
* A la trame 69 on voit que la machine client essaye de se connecter au serveur via le port 80 (etabli une connexion SYN)
* Mais a la trame 70 on voit on voit que le serveur envoie qu'il ne sais pas se connecter au serveur il envoie un RST (reset) à la machine client-1 ce qui veut dir qu'il demande un réinitialisation de connexion car il n'a pas su se connecter.
* En essayant avec un "links http://www.formation.lab" on a la même chose (trame 91 à 96)

ph

* Comme on sait que le problème viens du server WWW on va verifier la configue du server, voir sur quel port il écoute et voir si le serveur apache est activé.

ph


* On voit que la config du server est ok et que le server est bien activer, mais on voit avec netstat -nltp que le serveur n'écoute pas sur le port 80 mais 8080.

## Description du problème

On voit avec wireshark que l'on arrive pas a se connecter au serveur car le serveur envoi un tram TCP avec [RST] ce qui veut dir reset donc le serveur veut essayer de rénitialiser une connexion. Donc la problème viens de la connexion et souvent quand on a un RST ca peut venir du port de connexion. Avec netstat on voit bien que le serveur n'écoute pas sur le port 80 ce qui nous confirme que le problème vien surment du fait que le serveur na pas été configurer pour écouter sur le port 80.



## Proposition de solution

* Pour résoudre se problème on va devoir changer la config du serveur apache (apache2.conf) pour qu'il écoute sur le port 80 (Listen 80)

ph


* Apres ca on peut relancer le serveur pour appliquer les modifications et vérifier si le serveur écoute maintenant sur le port 80

ph

* On peut maintenant se connecter au server depuis la machine client-1 et on peut voir que la machine récupère bien la page avec les trames ci dessou (169 à 195)


