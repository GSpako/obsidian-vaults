# Git rebase: explicación clara y práctica  
  
## ¿Qué es `git rebase`?  
  
`git rebase` es un comando de Git que sirve para **mover o reaplicar commits** de una rama sobre otra base distinta.  
  
Dicho de forma simple:  
  
- con `merge`, Git **une** dos historias  
- con `rebase`, Git **reescribe** la historia para que parezca lineal  
  
Por eso se suele decir que `rebase` “coloca tus cambios encima de la versión más reciente” de otra rama.  
  
---  
  
## Idea intuitiva  
  
Imagina esta situación:  
  
- existe una rama principal: `main`  
- tú creaste una rama: `feature`  
- mientras trabajabas, `main` avanzó con nuevos commits  
  
Historia inicial:  
  
```bash  
A---B---C main  
     \  
      D---E feature
```
Ahora `main` tiene cambios nuevos:
```bash  
A---B---C---F---G main  
     \  
      D---E feature
```
Si haces:

git checkout feature  
git rebase main

Git toma los commits `D` y `E`, los “despega” de donde estaban y los vuelve a aplicar encima de `G`:
```bash  
A---B---C---F---G main  
	             \  
	              D'---E' feature
```
Observa que aparecen `D'` y `E'` y no `D` y `E`.

Eso ocurre porque **rebase crea commits nuevos**, aunque el contenido pueda ser muy parecido.

---

## Diferencia entre `merge` y `rebase`

### Con `merge`

git checkout feature  
git merge main

Resultado típico:
```bash  
A---B---C---F---G main  
     \             \  
      D---E---------M feature
```
Se crea un commit de merge `M`.

### Con `rebase`

git checkout feature  
git rebase main

Resultado:
```bash  
A---B---C---F---G---D'---E' feature
```
La historia queda más limpia y lineal.

---

## ¿Para qué sirve?

`git rebase` se usa mucho para:

- actualizar una rama de trabajo con los cambios más recientes de `main`
- mantener un historial más lineal y fácil de leer
- ordenar, combinar o editar commits antes de integrar cambios
- limpiar una rama antes de hacer un pull request

---

## Comando básico

git rebase main

Esto significa:

> “Reaplica los commits de mi rama actual sobre `main`”.

Normalmente se hace así:

git checkout feature  
git fetch origin  
git rebase origin/main

---

## Ejemplo paso a paso

Supón que estás en tu rama:

git checkout feature-login

Actualizas referencias del remoto:

git fetch origin

Rebases sobre la rama principal remota:

git rebase origin/main

Si no hay conflictos, Git reescribe tus commits y listo.

---

## ¿Qué pasa si hay conflictos?

Durante un `rebase`, Git reaplica commit por commit.  
Si alguno entra en conflicto con cambios de la rama base, el proceso se detiene.

Git te avisará de algo como esto:

CONFLICT (content): Merge conflict in archivo.txt

### Flujo para resolverlo

1. Abres los archivos en conflicto
2. Corriges el contenido manualmente
3. Los marcas como resueltos
4. Continúas el rebase

Comandos:

git add archivo.txt  
git rebase --continue

Si quieres cancelar todo el proceso:

git rebase --abort

Si quieres saltarte el commit conflictivo:

git rebase --skip

---

## Comandos importantes de rebase

### Continuar después de resolver conflictos

git rebase --continue

### Cancelar el rebase

git rebase --abort

### Saltar el commit actual

git rebase --skip

---

## Rebase interactivo

Una de las formas más útiles de `rebase` es el **rebase interactivo**:

git rebase -i HEAD~3

Esto permite modificar los últimos 3 commits.

Se abrirá algo parecido a esto:

pick a1b2c3 Primer commit  
pick d4e5f6 Segundo commit  
pick g7h8i9 Tercer commit

Puedes cambiar `pick` por otras opciones.

### Opciones comunes

- `pick`: dejar el commit tal cual
- `reword`: cambiar el mensaje del commit
- `edit`: pausar para modificar el commit
- `squash`: unir este commit con el anterior
- `fixup`: unirlo con el anterior, descartando su mensaje
- `drop`: eliminar el commit

---

## Ejemplo de squash

Si tienes esto:

pick a1b2c3 Añade login  
pick d4e5f6 Corrige typo  
pick g7h8i9 Ajusta estilos

Y lo cambias a:

pick a1b2c3 Añade login  
squash d4e5f6 Corrige typo  
squash g7h8i9 Ajusta estilos

Git unirá esos tres commits en uno solo.

Esto es útil para dejar un historial más limpio antes de compartir cambios.

---

## Cuándo usar `rebase`

Suele ser buena idea usar `rebase` cuando:

- trabajas en tu rama local y quieres actualizarla con `main`
- todavía no has compartido esos commits con otras personas
- quieres limpiar commits antes de abrir o fusionar una rama
- prefieres un historial lineal

---

## Cuándo tener cuidado

Hay una regla muy conocida:

> **No hagas rebase sobre commits compartidos públicamente si otras personas ya trabajan sobre ellos.**

¿Por qué?

Porque `rebase` **reescribe la historia**.  
Eso cambia los identificadores de los commits y puede complicar el trabajo de otros.

### Mala idea

- haces push de una rama
- otra persona basa trabajo en ella
- tú haces `rebase` y luego `push --force`

Eso puede romper la sincronización del equipo si no se coordina bien.

---

## `git pull --rebase`

A veces verás este comando:

git pull --rebase

Hace dos cosas:

1. descarga cambios del remoto
2. reaplica tus commits locales encima de esos cambios

Sirve para evitar commits de merge automáticos al hacer `pull`.

---

## `push` después de un rebase

Como `rebase` reescribe commits, puede que Git no te deje hacer un `push` normal.

Entonces se suele usar:

git push --force-with-lease

Mejor que `--force` a secas, porque es más seguro.

### Recomendación

Usa:

git push --force-with-lease

en lugar de:

git push --force

---

## Diferencia mental simple

Una forma fácil de recordarlo:

- **merge**: “une historias”
- **rebase**: “mueve mi trabajo para que parezca hecho encima de la versión nueva”

---

## Ventajas de `rebase`

- historial más limpio
- commits más ordenados
- lectura más sencilla del proyecto
- útil para preparar ramas antes de integrarlas

## Desventajas o riesgos

- reescribe la historia
- puede confundir si no entiendes qué está pasando
- puede causar problemas si se usa sobre ramas compartidas
- resolver conflictos durante rebase puede ser pesado si hay muchos commits

---

## Flujo recomendado habitual

### Actualizar tu rama con `main`

git checkout feature  
git fetch origin  
git rebase origin/main

### Si hay conflictos

git add .  
git rebase --continue

### Subir después del rebase

git push --force-with-lease

---

## Ejemplo real de trabajo

Supón que trabajas en una funcionalidad:

git checkout -b feature-perfil

Haces varios commits:

git add .  
git commit -m "Añade vista de perfil"  
  
git add .  
git commit -m "Corrige avatar"  
  
git add .  
git commit -m "Ajusta estilos del perfil"

Antes de abrir PR, quieres dejarlo más limpio:

git rebase -i HEAD~3

Y unes los commits pequeños con `squash`.

Después actualizas con `main`:

git fetch origin  
git rebase origin/main

Y finalmente subes:

git push --force-with-lease

---

## Resumen rápido

`git rebase` sirve para:

- reaplicar commits sobre una nueva base
- mantener un historial lineal
- limpiar commits con rebase interactivo
- actualizar tu rama con los cambios recientes de otra

Pero hay que recordar esto:

- **sí** en ramas locales o controladas
- **cuidado** en ramas compartidas
- después de reescribir historial, probablemente necesitarás `push --force-with-lease`

---

## Chuleta rápida

# Reaplicar tu rama sobre main  
git rebase main  
  
# Rebase sobre la rama principal remota  
git fetch origin  
git rebase origin/main  
  
# Rebase interactivo de los últimos 3 commits  
git rebase -i HEAD~3  
  
# Continuar tras resolver conflictos  
git rebase --continue  
  
# Cancelar rebase  
git rebase --abort  
  
# Saltar commit conflictivo  
git rebase --skip  
  
# Subir cambios reescritos  
git push --force-with-lease

---

## Frase final para recordarlo

**`rebase` no mezcla historias: reubica tus commits para que parezca que nacieron desde una base más reciente.**