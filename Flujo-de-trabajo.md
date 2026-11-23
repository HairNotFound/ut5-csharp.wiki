# Flujo de trabajo

## Ramas

- `main`: versión entregable. Solo recibe `develop` al final de cada sprint, mediante pull request del jefe.
- `develop`: integración. Aquí llegan todas las tareas terminadas.
- `feature/<tarea>`: una rama por issue. Su nombre viene escrito en cada issue.
- **En cadena:** tu primera tarea de cada repo sale de `develop`; las siguientes del mismo repo salen de tu tarea anterior. Así José las junta en orden sin conflictos.

`main` y `develop` están protegidas: no se puede hacer push directo y todo cambio necesita un pull request aprobado.

## Paso a paso

```bash
git clone https://github.com/HairNotFound/<repo>.git
cd <repo>
git switch develop
git pull
git switch -c feature/<tarea>
# ... programar ...
git add .
git commit -m "feat: descripción corta de lo que hace"
git push -u origin feature/<tarea>
```

Después abre el enlace de tu tarea en [[Enlaces de los pull requests|Enlaces-de-pull-requests]] → pega la descripción de tu guía (`Closes #número` y tus horas) → **Create pull request**. No lo juntes: lo hace José al final.

## Mensajes de commit

| Prefijo | Cuándo |
|---|---|
| `feat:` | Funcionalidad nueva |
| `fix:` | Corrección de un error |
| `docs:` | Documentación |
| `style:` | Formato, CSS o cambios que no afectan a la lógica |
| `refactor:` | Reorganizar código sin cambiar lo que hace |

Ejemplos: `feat: calcular la mediana del array`, `fix: división entre cero en la media`.

## Pizarra

1. Al empezar una tarea, mueve su issue de **TO DO** a **DOING**.
2. Al abrir el pull request, deja un comentario en el issue.
3. Cuando el jefe fusiona, el issue se cierra solo (por el `Closes #n`) y pasa a **DONE**.
4. Pon tus horas en la descripción de cada pull request.
5. Guarda tus capturas en `docs/capturas/<tu-nombre>/` y súbelas con la tarea.
