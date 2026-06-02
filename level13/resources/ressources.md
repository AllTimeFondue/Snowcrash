# Fichier & Permissions

```bash
$> pwd
/home/user/level13
$> ls -la
-rwsr-sr-x 1 flag13  level13 7303 Aug 30  2015 level13*
```

Il n'y a qu'un seul fichier d'interet, level13, un executable suid flag13.


# Analyse de l'executable

```bash
$> ./level13
UID 2013 started us but we we expect 4242

$> cat /etc/passwd | grep 4242
$>
```

Aucun utilisateur present qui possede l'ID 4242.
Impossible de creer un user d'ID 4242.

```bash
$> strace ./level13
getuid32()                              = 2013
getuid32()                              = 2013
fstat64(1, {st_mode=S_IFCHR|0620, st_rdev=makedev(136, 0), ...}) = 0
mmap2(NULL, 4096, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0xb7fda000
write(1, "UID 2013 started us but we we ex"..., 42UID 2013 started us but we we expect 4242
) = 42
exit_group(1)                           = ?
```

getuid() renvoie le real user id, setuid() change le effective user id du process.
Donc impossible de creer un programme qui setuid(4242) puis lancer system(./level13) car le rUID sera toujours celui de level13.

gdb permet de desassembler l'executable ce qui nous permet de voir le code asm.

```bash
$> gbd ./level13
(gdb) disassemble main
Dump of assembler code for function main:
   0x0804858c <+0>:	    push   ebp
   0x0804858d <+1>:	    mov    ebp,esp
   0x0804858f <+3>:	    and    esp,0xfffffff0
   0x08048592 <+6>:	    sub    esp,0x10
   0x08048595 <+9>:	    call   0x8048380 <getuid@plt>           # call getuid
   0x0804859a <+14>:	    cmp    eax,0x1092                       # comp avec ret de getuid
   0x0804859f <+19>:	    je     0x80485cb <main+63>              # jmp line 63 --> Affiche le token si le retour de getuid est 4242 
   0x080485a1 <+21>:	    call   0x8048380 <getuid@plt>
   0x080485a6 <+26>:	    mov    edx,0x80486c8
   0x080485ab <+31>:	    mov    DWORD PTR [esp+0x8],0x1092
   0x080485b3 <+39>:	    mov    DWORD PTR [esp+0x4],eax
   0x080485b7 <+43>:	    mov    DWORD PTR [esp],edx
   0x080485ba <+46>:	    call   0x8048360 <printf@plt>           # Affiche le msg error
   0x080485bf <+51>:	    mov    DWORD PTR [esp],0x1
   0x080485c6 <+58>:	    call   0x80483a0 <exit@plt>
   0x080485cb <+63>:	    mov    DWORD PTR [esp],0x80486ef
   0x080485d2 <+70>:	    call   0x8048474 <ft_des>
   0x080485d7 <+75>:	    mov    edx,0x8048709
   0x080485dc <+80>:	    mov    DWORD PTR [esp+0x4],eax
   0x080485e0 <+84>:	    mov    DWORD PTR [esp],edx
   0x080485e3 <+87>:	    call   0x8048360 <printf@plt>           # Affiche le token ? 
   0x080485e8 <+92>:	    leave  
   0x080485e9 <+93>:	    ret    
End of assembler dump.
```

On voit qu'apres le premier appel a getuid(), on compare la valeur de retour a 4242 et on jump si elles sont egales.
Il n'y a pas de jump entre cette instruction (je) et le call a exit donc:
si au moment du cmp, eax n'est pas egal a 4242, on peut supposer que la suite du code correspond a l'affichage du message d'erreur. 
De ce fait le code apres l'appel a exit doit surement nous donner l'information qu'on veut.


# Solution

Avec gdb, il est possible d'executer pas a pas le programme et d'en modifier les variables, mais aussi les registres. 
Il nous suffit donc de remplacer la valeur stockee dans eax par 4242 avant le cmp.

```bash
$>gdb ./level13
(gdb) break getuid
(gdb) run
(gdb) s
Single stepping until exit from function getuid,
which has no line number information.
0x0804859a in main ()
(gdb) set $eax=4242
(gdb) p $eax
$1 = 4242
(gdb) s
Single stepping until exit from function main,
which has no line number information.
your token is 2A31L79asukciNyi8uppkEuSx
```

# Websites

https://www.sourceware.org/gdb/documentation/


# En plus

La syntaxe de disassembly de gdb est AT&T par defaut.
Pour desassembler en intel:
```bash
(gdb) set disassembly-flavor intel
```