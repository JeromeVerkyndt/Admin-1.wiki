# Situation 1

## Collecte des symptômes
la situation: Le site web interne de l'entreprise qui vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?

* Pour commencer, je lance une capture Wireshark sur la machine client-1 et je tape dans la machine client-1 "links http://www.formation.lab".
* On voit dans Wireshark que le resolver fonctionne bien, car récupère bien l'adresse du serveur (trame 65 à 68)
* À la trame 69 on voit que la machine client essaye de se connecter au serveur via le port 80 (établi une connexion SYN)
* Mais à la trame 70, on voit que le serveur envoie qu'il ne sait pas se connecter au serveur, il envoie un RST (reset) à la machine client-1, ce qui veut dire qu'il demande une réinitialisation de connexion, car il n'a pas su se connecter.
* En essayant avec un "links http://192.168.0.4" on a la même chose (trame 91 à 96).

<img width="1462" alt="jj" src="https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/e9097a87-a2ed-47d2-b4ca-632c6fd70c14">

voila la capture complète: [https://ephec-my.sharepoint.com/:u:/r/personal/he202114_students_ephec_be/Documents/wireshark%20troobleshhotin/1.1.pcapng?csf=1&web=1&e=Vjmb7z](capture)

* Comme on sait que le problème viens du server WWW on va verifier la configue du server, voir sur quel port il écoute et voir si le serveur apache est activé.

![IMG_7789](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/783338ff-fe79-48df-8514-df71438f6084)

* On voit que la config du server est ok et que le server est bien activer, mais on voit avec netstat -nltp que le serveur n'écoute pas sur le port 80 mais 8080.

## Description du problème

On voit avec Wireshark que l'on n'arrive pas à se connecter au serveur, car le serveur envoie un tram TCP avec [RST] ce qui veut dire reset donc le serveur veut essayer de réinitialiser une connexion. Donc le problème vient de la connexion et souvent quand on a un RST ca peut venir du port de connexion. Avec netstat, on voit bien que le serveur n'écoute pas sur le port 80 ce qui nous confirme que le problème vient sûrement du fait que le serveur n'a pas été configuré pour écouter sur le port 80.



## Proposition de solution

* Pour résoudre se problème on va devoir changer la config du serveur apache (apache2.conf) pour qu'il écoute sur le port 80 (Listen 80)

![IMG_7793](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/b38b58ed-20cd-4e5e-8fac-c91b78548d4d)

* Apres ca on peut relancer le serveur pour appliquer les modifications et vérifier si le serveur écoute maintenant sur le port 80

![IMG_7792](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/e3e38633-bffe-4aa8-b891-62ce7c0bb175)

* On peut maintenant se connecter au server depuis la machine client-1 et on peut voir que la machine récupère bien la page avec les trames ci dessou (169 à 195)

<img width="1449" alt="der" src="https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/2a43f659-385a-4cd5-b2dc-942b492544d1">


# Situation 2

## Collecte des symptômes
situation: La page d'accueil du site web interne de l'entreprise qui vous consulte a toujours été accessible depuis www.formation.lab ou encore 192.168.0.4. Aujourd'hui, ce lien ne donne plus de résultats.... Étrange car le site reste pourtant accessible via 192.168.0.4/index.html.  Qu'a-t-il pu se passer ?

On fait une requête au serveur avec la machine client "links http://www.formation.lab" et on regarde avec la capture wireshark ce que ça fait.
* Trame 12: Le client fait une requête http au serveur formation.lab (GET). Un requête d'une ressource à la racine du serveur
* Trame 14: Le serveur envoie au client "404 not found" ce qui veut dir qu'il n'a pas trouver (localiser) les ressource demandé.

On a fait la même chose avec "links http://192.168.0.4" et on a la même chose comme résultat dans les trame
* Trame 29: Le client fait une requête http au serveur formation.lab (GET). Un requête d'une ressource à la racine du serveur
* Trame 31: Le serveur envoie au client "404 not found" ce qui veut dir qu'il n'a pas trouver (localiser) les ressource demandé.

Parcontre quand on fait avec "links http://192.168.0.4/index.html" là la machine client arrive bien a récupérer la page index du site
* Trame 39: Le client demande une ressource "index.html" 
* Trames 38 à 47: Le serveur envoie bien avec TCP les ressource de la page index.html demander par la requête http précédente
* Trame 48:indique que la requête http précédente à été traité avec succès par le serveur (les ressources de la page ont bien été trouver et envoyé au client)

<img width="1461" alt="t" src="https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/c6adaba2-55ac-4958-8eec-362d218608f9">

Voila la capture: [https://ephec-my.sharepoint.com/:u:/r/personal/he202114_students_ephec_be/Documents/wireshark%20troobleshhotin/2.1.pcapng?csf=1&web=1&e=DNjUOU](capture partie 1)


## Description du problème

Le problème vient de la configuration du serveur. Il n'y a pas de fichiers à envoyer par défaut par le serveur quand il n'y a pas de pages spécifiées dans le lien HTTP. Car quand on ajoute "/index.html" il affiche bien cette page html.


## Proposition de solution

Pour résoudre ce problème il faut modifier la configuration du serveur apache pour qu'il envoie bien par défaut le fichier "index.html". Il faut ajouter ces trois dernière lignes.

![IMG_7788](https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/be6f014c-ec4a-47a3-8c4c-83ba75aa3aef)

Et maintenat on voit bien avec les tramme wiresharque que juste en faisant "links http://www.formation.lab" il envoit bien une page html au client (la page est la page index.html) sans devoir la spécifier dans la reqête http.
Trame 9: Le client fait une requête http au serveur formation.lab (GET). Un requête d'une ressource à la racine du serveur
trames 10 à 17: Le serveur envoie bien avec TCP les ressource de la page (index.html) demander par la requête http précédente
Trame 18:indique que la requête http précédente à été traité avec succès par le serveur (les ressources de la page ont bien été trouver et envoyé au client)

<img width="1463" alt="Sans titred" src="https://github.com/JeromeVerkyndt/Admin-1/assets/92804246/3509ea79-1b3c-4881-bdc8-db552caec408">

Voila la capture:[https://ephec-my.sharepoint.com/:u:/r/personal/he202114_students_ephec_be/Documents/wireshark%20troobleshhotin/2.2.pcapng?csf=1&web=1&e=VadWSB](capture partie 2)


