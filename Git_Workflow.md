# Git Workflow

## a. Convención de commits
Los commits deben seguir una convención clara para mantener un historial ordenado.  
Se recomienda usar **Conventional Commits** con los siguientes prefijos:  
- `feat:` → nueva funcionalidad  
- `fix:` → corrección de errores  
- `docs:` → cambios en documentación  
- `style:` → cambios de formato (espacios, indentación, etc.)  
- `refactor:` → mejoras internas sin alterar funcionalidad  
- `test:` → pruebas añadidas o modificadas  
- `chore:` → tareas menores o de mantenimiento  


## b. Frecuencia de push/pull
- Se debe hacer **pull** de `develop` antes de empezar a trabajar para evitar conflictos.  
- Se recomienda hacer **push** al terminar una tarea o avance significativo.  
- Como mínimo, un **push** por día de trabajo y un **pull** antes de crear un PR.  


## c. Política de pull requests
- Las ramas `feature/*` deben integrarse a `develop` mediante Pull Request (PR).  
- Ningún cambio se hace directamente en `main`.  
- Cada PR debe contener:  
  - Descripción clara de lo que se cambió.  
  - Relación con la tarea o issue correspondiente.  
- Al menos **una revisión** antes de hacer merge.  
- El paso de `develop` a `main` solo se hace cuando el código está probado y estable.