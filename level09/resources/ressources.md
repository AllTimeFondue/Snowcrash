# Fichiers & Permissions

``` bash
$> pwd
/home/user/level09

$> ls -l
-rwsr-sr-x 1 flag09  level09 7640 Mar  5  2016 level09*
----r--r-- 1 flag09  level09   26 Mar  5  2016 token
```

On trouve 
    - Un executable avec droit suid flag09 
    - Un ficher texte readable par tout le monde sauf flag09

```bash
$> cat token
f4kmm6p|=�p�n��DB�Du{��
vim token
f4kmm6p|=<82>^?p<82>n<83><82>DB<83>Du{^?<8c><89>
```


# Analyse du fichier

``` bash
$> ./level09
You need to provied only one arg.

$> ./level09 token
tpmhr

$> ./level09 0123456789
02468:<>@B
```

On remarque que l'output du programme fait la meme longueur que l'argument.
Il semble augmenter 0 puis 1 puis 2 puis etc... le code ascii de chaque char.


## Reverse

``` bash
$> ltrace ./level09
__libc_start_main(0x80487ce, 1, 0xbffff7f4, 0x8048aa0, 0x8048b10 <unfinished ...>
ptrace(0, 0, 1, 0, 0xb7e2fe38)                                                        = -1
puts("You should not reverse this"You should not reverse this
)                                                   = 28
+++ exited (status 1) +++
```

Le programme se trace tout seul et un programme ne peut avoir qu'un seul traceur (ici lui meme).
Le programme detecte qu'on essaye de le tracer et modifie son comportement.
ltrace, strace et gdb sont donc inutiles.


# Solution

Il suffit d'ecrire un petit programme qui fait l'inverse de l'encodage applique sur le token.
A savoir decaler la valeur ascii de la position du char dans le token.
On recupere les valeurs des characteres non imprimables grace a vim. A noter qu'on recupere les valeurs hexadecimales.
A preciser que '^?' correspond a CTRL + ? a.k.a delete donc 127.

```bash
$> cat test.c
```
```c
#include <stdio.h>

int main() {

    // f4kmm6p|=<82>^?p<82>n<83><82>DB<83>Du{^?<8c><89>
    int token[25] = {
        'f',
        '4',
        'k',
        'm',
        'm',
        '6',
        'p',
        '|',
        '=',
        130,
        127,
        'p',
        130,
        'n',
        131,
        130,
        'D',
        'B',
        131,
        'D',
        'u',
        '{',
        127,
        140,
        137
    };

    int i = 0;
    while (i < 25) {
        printf("%c", token[i] - i);
        i++;
    }
    printf("\n");
    return 0;
}
```

```bash
$> ./a.out
f3iji1ju5yuevaus41q1afiuq
$> su flag09
$> getflag
Check flag.Here is your token : s5cAJpM8ev6XHw998pRWG728z
```