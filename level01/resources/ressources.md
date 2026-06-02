# Fichiers et permissions

Rien d'interessant dans le home


# Le fichier passwd

```bash
$> cat /etc/passwd | grep flag01
flag01:42hDRfypTqqnw:3001:3001::/home/flag/flag01:/bin/bash
$> su flag01
password:
su: Authentication failure
```

En essayant 42hDRfypTqqnw, ca ne marche pas tel quel.
C'est normal. Ca correspond a ce qui ce faisait avant.
Le mot de passe de chaque user etait stocke dans passwd sous forme de hash.
Il nous faut donc un software de dehashage.


# John the ripper

Le nom du fichier du level00 est un indice.
John the ripper est un outil de dehashage.
Le software n'etant pas installe, on doit creer un docker dans lequel on l'installe

Dans le docker:
```bash
$> echo 42hDRfypTqqnw > password && john password
Using default input encoding: UTF-8
Loaded 1 password hash (descrypt, traditional crypt(3) [DES 256/256 AVX2])
Will run 24 OpenMP threads
Proceeding with single, rules:Single
Press 'q' or Ctrl-C to abort, almost any other key for status
Almost done: Processing the remaining buffered candidate passwords, if any.
Proceeding with wordlist:/usr/share/john/password.lst, rules:Wordlist
abcdefg          (?)
```

Ici, john the ripper analyse la string comme etant un hash de type descrypt. 
Ce type de hash etait beaucoup employe dans les systeme unix pour stocker les password dans /etc/passwd, 
litteralement comme ce que l'on voit.
Les 2 premiers characteres correspondent au sel. Ce type ne hashage est plutot faible (john l'a craque tres rapidement)
John va piocher dans un dictionnaire de mots et applique l'algo de hash puis compare le hash qu'on lui donne et celui qu'il a produit.
C'est donc une attaque en brut force.

Dans la vm:
```bash
$> su flag01
password:abcdefg
Don't forget to launch getflag !
$> getflag
Check flag.Here is your token : f2av5il02puano7naaf6adaaf
```


# Websites

https://www.malekal.com/les-repertoires-systemes-arborescence-linux/
https://www.ibm.com/docs/fr (pour /etc/passwd)
https://fr.wikipedia.org/wiki/John_the_Ripper