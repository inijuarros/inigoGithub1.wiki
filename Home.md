# Wiki de Inigo
## comandos git

## git commit
Crea un comit (uso simplificado con -m "nombre del commit")

## git checkout
permite cambiar de rama o de commit(para comit poner sha)

## git merge
junta dos ramas

## git push/pull
Enviar/recibir commit (push con dos puntos: eliminar branch)

## git add
antes del merge para añadir los elementos

## Git status -a
ver estado de archivos

## git [reset](https://stackoverflow.com/questions/3528245/whats-the-difference-between-git-reset-mixed-soft-and-hard).

* --soft: uncommit changes, changes are left staged (index).

* --mixed (default): uncommit + unstage changes, changes are left in working tree.

* --hard: uncommit + unstage + delete changes, nothing left.

