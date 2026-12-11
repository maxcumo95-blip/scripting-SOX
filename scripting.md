# NF1.UD6. Gestió i Automatització de Servidors amb Scripting en Bash

## Exercici 1.1: Control d'entorn i valors de retorn (check_root.sh)

Dissenya un script anomenat check_root.sh per verificar si qui l'executa té permisos suficients al servidor.

Requisits:

Comprova si l'script s'executa com a superusuari (root, UID = 0) utilitzant $(id -u).
Si no s'executa com a root, mostra per pantalla: "Error: Aquest script requereix privilegis de superusuari." i finalitza amb el codi de retorn 1.
Si s'executa com a root, mostra per pantalla l'usuari actual i el directori de treball $PWD, i finalitza amb el codi de retorn 0.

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

Comprova si s'ha passat un argument $#. Si no, mostra per pantalla: "Error: Cal indicar un directori." i finalitza amb el codi de retorn 1.
Comprova si l'argument és un directori existent -d. Si no, mostra per pantalla: "Error: El directori indicat no existeix." i finalitza amb el codi de retorn 2.
Si tot és correcte, calcula l'espai ocupat pel directori amb la comanda du -sh [directori] i mostra per pantalla: "L'espai ocupat pel directori [directori] és de [espai] bytes." i finalitza amb el codi de retorn 0.

### Solució

``` bash

```