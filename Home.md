# Admin Cheatsheet

## Commandes linux

#man = manuel  
#ls = répertoir 
#ls -a = rep tous (all)  
#ls -l = détaille fichier du repertoir ex propriétaire.  
#touch  fichier_1 = créer ficher  
#gerp = retouver un mots ou une suite de mots dans fichier (gerp « voiture » fichier.txt)  
#mkdir TP1 (créer repertoire)  
#echo -e « texte a écrire dans le fichier «  >  fichier1.txt (<,>,|)  
#vi fichier1.txt (éditer le fichier)  
#head -n 20 fichier.txt (affiche 20 premiere ligne)  
#tail -n 20 fichier.txt (affiche 20 dernière ligne)(tail -n 2 fichier.txt | gerp «voiture »)   
#sudo adduser jerome (créer user)  
#sudo groupadd  L1 (créer groupe)  
#sudo usermod -aG L1 jerome (associer jeromme au grp L1)  
#sudo chown jerome fichier.txt (changer propriétaire fichier )  
#sudo chgrp L1 fichier  
#chmod (pour changer les permission d’un fichier ex :777 ou 640)  
#umask 022 (défini les permision des futur fichier créer par defauut ici 022 donc permision fichier = 644) 
#ps (affiche les processus en cour d’execution)  
#kill PID (pid = id processus et -9 pour forcer l’arrret du processuce)   
#pkill nom_processus (stopper avec le nom processus)   
#sudo yum install emacs (installer Emacs centOS)   
#sudo apt install emacs (installer Emacs ubuntu)  
#yum update et apt update (met a jour les paquets)  
#yum list installed (liste programme installer centOS)  
#apt list –installed (liste programme installer ubuntu) 

## Commandes réseau

#ip addr (info de configuration d’interface)  
#ping addresseip (envoi un ping)  
#arp (consulte table arp de la machine avec add ip et mac)  
#route (gère la table de routage)  
#traceroute adresseip (pour connaitre le chemin d’un paquet)  
#netstat (est utilisé pour afficher des informations sur les connexions réseau, les tables de routage, les interfaces réseau…)  
#ssh utilisateur@adresseip_ou_domaine ((Secure Shell) permet d'établir une connexion sécurisée à distance avec une machine distante via le protocole SSH)  
#scp fichier1.txt utilisateur@adresseip_ou_nomMachine:chemin_destination ((Secure Copy Protocol) permet de copier des fichiers de manière sécurisée entre votre machine locale et une machine distante.)  
#sftp utilisateur@adresseip_ou_nomMachine ((Secure File Transfer Protocol) permet de transférer des fichiers de manière sécurisée entre votre machine locale et une machine distante via une interface en ligne de commande similaire à FTP.) 
