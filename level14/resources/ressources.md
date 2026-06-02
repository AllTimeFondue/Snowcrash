# Fichier & Permissions

```bash
$> ls -l
dr-x------ 1 level14 level14  100 Mar  5  2016 .
d--x--x--x 1 root    users    340 Aug 30  2015 ..
-r-x------ 1 level14 level14  220 Apr  3  2012 .bash_logout
-r-x------ 1 level14 level14 3518 Aug 30  2015 .bashrc
-r-x------ 1 level14 level14  675 Apr  3  2012 .profile
```

Auncun fichier d'interet

# Reseau

```bash
$> ss -tulnp
netid  State      Recv-Q Send-Q                                   Local Address:Port                                     Peer Address:Port 
udp    UNCONN     0      0                                                    *:68                                                  *:*     
tcp    LISTEN     0      128                                                 :::4646                                               :::*     
tcp    LISTEN     0      128                                                 :::4747                                               :::*     
tcp    LISTEN     0      128                                                 :::80                                                 :::*     
tcp    LISTEN     0      128                                                 :::4242                                               :::*     
tcp    LISTEN     0      128                                                  *:4242                                                *:*     
tcp    LISTEN     0      32                                           127.0.0.1:5151                                                *:* 
```

Rien d'interessant ici.

Depuis le debut on utilise la commande getflag, on va essayer de la reverse en suivant la meme strategie que le niveau d'avant.

# Solution

De la meme maniere que le level13, il faut utiliser gdb.
On remarque que le programme getflag lance ptrace, en utilisant:

```bash
$> gdb getflag
(gdb) break main
(gdb) run
You should not reverse this
(gdb) disas main
0x08048989 <+67>:	call   0x8048540 <ptrace@plt>
0x0804898e <+72>:	test   %eax,%eax
0x08048990 <+74>:	jns    0x80489a8 <main+98>
(gdb) break ptrace
(gdb) run
(gdb) c
(gdb) s
(gdb) p $eax
$2 = -1
```

Un programme ne peut etre "observe" que par un seul autre programme de type s/l/ptrace.
C'est vrai aussi pour gdb.

L'instruction jns indique que l'on jump uniquement si eax est negatif.
On peut donc essayer de rendre eax positif a ce moment la pour bypass le comportement normal du programme.
Apres il suffit de modifier la valeur de retour de getuid() pour qu'elle corresponde a flag14 et on obtient le flag.

```bash
$> gdb level14
(gdb) break ptrace
(gdb) break getuid
(gdb) run
(gdb) s
Single stepping until exit from function ptrace
(gdb) set $eax=0
(gdb) s
(gdb) s
Single stepping until exit from function getuid
(gdb) set $eax=3014
(gdb) s 
Single stepping until exit from function main,
which has no line number information.
Check flag.Here is your token : 7QiHafiNa3HVozsaXkawuYrTstxbpABHD8CPnHJ
```
