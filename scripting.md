# NF1.UD6. Gestió i Automatització de Servidors amb Scripting en Bash

## Bloc 1: Scripts Bàsics i Control de Flux

## Exercici 1.1: Control d'entorn i valors de retorn (check_root.sh)

Dissenya un script anomenat check_root.sh per verificar si qui l'executa té permisos suficients al servidor.

Requisits:

1. Comprova si l'script s'executa com a superusuari (root, UID = 0) utilitzant $(id -u).
2. Si no s'executa com a root, mostra per pantalla: "Error: Aquest script requereix privilegis de superusuari." i finalitza amb el codi de retorn 1.
3. Si s'executa com a root, mostra per pantalla l'usuari actual i el directori de treball $PWD, i finalitza amb el codi de retorn 0.

### Solució

``` bash
#!/bin/bash
# mira si id del usuari és 0
if [[ "$(id -u)" -eq 0 ]]; then
# mira el nom de l'usuari
        whoami
# mostra ruta
        echo "$PWD"
# surt sense donar codi d'error
        exit 0
else
# si l'id no és 0, vol dir que no es root, mostra un missatge dient que es necessita root
        echo "necessites root"
# surt amb codi d'error 1
        exit 1
fi
```

![](/img/activitat1.png)

## Exercici 1.2: Validació de paràmetres i càlcul d'espai (check_space.sh)

Crea un script anomenat check_space.sh que rebi com a argument la ruta d'un directori del sistema.

Requisits:

1. Comprova si s'ha passat un argument $#. Si no, mostra per pantalla: "Error: Cal indicar un directori." i finalitza amb el codi de retorn 1.
2. Comprova si l'argument és un directori existent -d. Si no, mostra per pantalla: "Error: El directori indicat no existeix." i finalitza amb el codi de retorn 2.
3. Si tot és correcte, calcula l'espai ocupat pel directori amb la comanda du -sh [directori] i mostra per pantalla: "L'espai ocupat pel directori [directori] és de [espai] bytes." i finalitza amb el codi de retorn 0.

### Solució

```bash
#!/bin/bash
# revisa si s'ha introduit un argument
if [[ "$#" = 0 ]]; then
        echo "indica un directori"
        exit 1
fi
# si s'ha fet, revisa si l'argument introduit és un directori existent
if [ ! -d "$1" ]; then
        echo "el directori no existeix"
        exit 2
fi
# si tot és correcte, mostra el resultat
echo "el directori $1 ocupa:"

du -sh "$1"
# surt sense error
exit 0
```

![](/img/activitat2.png)

## Bloc 2: Gestió d'Usuaris i Grups

## Exercici 2.1: Creació d'un usuari amb validacions (crea_usuari.sh)

Requisits:

1. Comprova que l'script s'executi com a root. Si no, mostra un missatge i surt amb codi de retorn 1.
2. Valida que s'hagin rebut exactament 2 arguments $# -ne 2. En cas contrari, mostra "Ús: ./crea_usuari.sh \<usuari> \<contrasenya>" i surt amb codi 2.
3. Comprova si l'usuari ja existeix al sistema redirigint tota la sortida i d'errors a /dev/null: id "$1" &>/dev/null.
4. Si l'usuari ja existeix, mostra "L'usuari \<usuari> ja existeix al sistema." i surt amb codi 3.
5. Si l'usuari no existeix:
6. Crea l'usuari amb useradd -m -s /bin/bash "$1".
7. Assigna la contrasenya usant una canonada (pipe) amb echo "$1:$2" | chpasswd.
8. Mostra el missatge "Usuari \<usuari> creat correctament." i surt amb codi 0.

### Solució

```bash
#!/bin/bash
# si l'ID de l'usuari NO es igual a 0 (root) surt amb error 1
if [[ "$(id -u)" -ne 0 ]]; then
        echo "no root"
        exit 1
fi
# si els arguments introduits NO son exactament 2, surt amb error 2
if [[ "$#" -ne 2 ]]; then
        echo "escriu ./crea_usuari.sh <usuari> <contrasenya>"
        exit 2
fi
# busca si l'usuari està a /dev/null, si coincideix, diu el nom de l'usuari que ja existeix i surt amb codi d'error 3
if id "$1" &>/dev/null; then
        echo "usuari $1 ja existeix"
        exit 3
fi
# si tot va bé, crea l'usuari i estableix el segon argument com a contrasenya, juntament amb un missatge indicant que tot és correcte i sortir sense codi d'error
useradd -m -s /bin/bash "$1"
echo "$1:$2" | chpasswd
echo "usuari creat yayayyayyayayayyayay"
exit 0
```

![](/img/activitat3.png)
![](/img/activitat3S.png)
