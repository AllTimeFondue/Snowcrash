# Fichiers et permissions

```bash
$> pwd
/home/user/level00
$> ls -la
total 12
dr-xr-x---+ 1 level00 level00  100 Mar  5  2016 .
d--x--x--x  1 root    users    340 Aug 30  2015 ..
-r-xr-x---+ 1 level00 level00  220 Apr  3  2012 .bash_logout
-r-xr-x---+ 1 level00 level00 3518 Aug 30  2015 .bashrc
-r-xr-x---+ 1 level00 level00  675 Apr  3  2012 .profile
```

Les fichiers .profile .bashrc et .bash_logout sont des scripts et fichiers de config relatifs au shell bash de notre user.
On ne s'en preocupe pas.


# Commande find

La commande find permet de faire une recherche dans le systeme de fichier.

```bash
$> find / 2>/dev/null -user flag00
/usr/sbin/john
/rofs/usr/sbin/john
```


## Decomposition de la commande

- / :               Indique que l'on cherche depuis la racine 
- 2>/dev/null :     Permet de rediriger stderr vers un tty 'poubelle' (Permet de ne pas afficher les erreurs comme les 'Permission denied') 
- -user flag00 :    Selection uniquement les fichier appartenant au user flag00


# Recuperation du flag chiffre

```bash
$> cat /usr/bin/john
cdiiddwpgswtgt
$> su flag00
Password: 
su: Authentication failure
```

Ce flag ne fonctionne pas en l'etat pour acceder au user flag00. Il est sûrement chiffre


# Dechiffrage du flag

On utilise un site de dechiffrage basique comme celui en sources.
Parmis les propositions de dechiffrage, on voit 'nottoohardhere'
C'etait un code Cesar avec un decalage de 15

```bash
$> su flag00
Password:
Don't forget to launch getflag
$> getflag
Check flag.Here is your token : x24ti5gi3x0ol2eh4esiuxias
```


# Websites
https://www.dcode.fr/
