# Fichiers et permissions

```bash
$> pwd
/home/user/level02
$> ls -la
----r--r-- 1 flag02  level02 8302 Aug 30  2015 level02.pcap
```

L'extension pcap indique que c'est un fichier de capture reseau (packet capture).


# Analyse du fichier

On peut analyser level02.pcap avec le software wireshark (disponible sur les postes de l'ecole).

Pour ce faire on peut utiliser la commande scp pour recuperer le fichier .pcap sur le host.

Depuis le host:
```bash
$> scp -4 -P 4242 level02@<ip de la vm snowcrash>:~/level02.pcap  <emplacement voulu sur le host>
```

On peut ensuite ouvrir level02.pcap dans wireshark.

![](../../img/level02/Wireshark_s1.png)

En cherchant dans les paquets, on en repere un contenant Password:

![](../../img/level02/Wireshark_s2.png)

Un simple clique droit --> Follow --> TCP stream nous permet de retracer le dialogue complet.

![](../../img/level02/Wireshark_s3.png)

Les '.' correspondent a des characteres non imprimables, dont on peut savoir la valeur. 
Dans Wireshark, on clique sur le point et on analyse la partie data du paquet, en bas a gauche de la fenetre.

![](../../img/level02/Wireshark_s4.png)

En analysant chaque point, on se rend compte qu'ils ont tous pour valeur 7F. En ASCII, 7F correspond a delete.

ft_wandr...NDRel.L0L --> ft_waNDReL0L


# Solution

Dans la VM:
```bash
$> su flag02
password:ft_waNDReL0L
Don't forget to launch getflag !
$> getflag
Check flag.Here is your token : kooda2puivaav1idi4f57q8iq
```


# Websites

https://fr.wikipedia.org/wiki/Pcap
https://www.varonis.com/blog/how-to-use-wireshark
https://www.wireshark.org/docs/wsug_html_chunked/