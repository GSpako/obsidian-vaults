Use `git stash` to save changes on files into a separate vault you can then restore.

Simbolically the stash can be understood as git creating a new branch based on the current branch with all the unaplied changes, this works well because when unstashing chagnes, you can get conflicts, so its like merging two branches.

Usando el comando se guardan automaticamente todos los cambios en un stash


git stash list -> devuelve una lista de todos los stashes realizados, pero no se recomienda utilizar múltiples, 
git stash pop -> recupera y añade los cambios del último stash y lo élmina. Esto puede resultar en conflictos.
git stash clear -> borra la referencia a todos los stash (se pueden seguir encontrando con [[git reflog]]) 
git stash apply stash@{2} -> aplica los cambios de un stash en especifico, pero esto no lo borra de la lista de los stash
git stash drop stash@{5} -> hace el stash drop con un stash especifico, en este caso sería el 5
git stash show stash@{2} -> este comando muestra que archivos y la cantidad de modficicaciones de los mismos en un stash, no muestra los cambios en si mismo tho.
git stash save "nombre_del_stash" -> guradar un stash, pero con un nombre, lo caul es muy útil.
git stash list --stat -> muestra los mismos datos que el comando show, pero para todos los stash