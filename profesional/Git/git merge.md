`git merge` es un comando de Git que sirve para **unir los cambios de una rama en otra**.  
  
Dicho de forma simple:  
  
- tienes dos líneas de trabajo distintas  
- quieres combinar sus cambios  
- `git merge` crea una integración entre ambas  
  
Es una de las formas más comunes de incorporar una rama de trabajo a otra, por ejemplo una rama `feature` dentro de `main`.  
  
---  
  
## Idea intuitiva  
  
Imagina esto:  
  
```bash  
A---B---C main  
     \  
      D---E feature
```
Aquí:

- `main` tiene los commits `A`, `B`, `C`
- `feature` salió desde `B` y añadió `D` y `E`

Si te colocas en `main` y haces:

git merge feature

Git unirá ambas historias.

A menudo el resultado será algo así:
  
```bash  
A---B---C-------M main  
     \         /  
      D---E--- feature
```
`M` es un **merge commit**, un commit especial que representa la unión de las dos ramas.

---

## Qué hace realmente

`git merge` toma los cambios de otra rama y los integra en la rama actual.

Por eso importa mucho en qué rama estás parado.

### Ejemplo

Si haces:

git checkout main  
git merge feature

significa:

> “Quiero meter los cambios de `feature` dentro de `main`”.

Estrategias de merge:

fast forward: los cambios se han aplicado de forma automatica, ya que la rama a fusionar no ha tendo cambios desde que se actualizo la rama sobre la que fusionar.

recursive, orth: When doing a merge with two branches with a common ancestor, it goes over all the changes in both branches, if the changes on the branches didnt chage the same file, all the changes are applied. Otherwise it would raise an exception.













