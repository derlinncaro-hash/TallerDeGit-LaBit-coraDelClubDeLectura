# Taller de Git: La Bitácora del Club de Lectura

Ejercicio guiado para aprender el flujo básico de Git (`init`, `add`, `commit`,
`branch`, `merge`, resolución de conflictos) armando, entre todos, la lista de
lectura de un club de libros imaginario.

## Objetivo pedagógico

Al terminar, cada participante habrá:

- Creado un repositorio y hecho su primer commit.
- Guardado varios cambios y revisado el historial.
- Creado una rama para probar algo sin arriesgar el trabajo principal.
- Provocado y resuelto **a mano** un conflicto de merge real.
- Vuelto a mirar una versión vieja del archivo sin perder la actual.

No se usa GitHub ni ningún repositorio remoto: todo pasa en el disco local de
cada persona. Eso simplifica la logística y deja los conceptos remotos
(`push`, `pull`, `clone` de otro servidor) para una segunda sesión.

## Público y duración

| | |
|---|---|
| Nivel | Cero experiencia previa con control de versiones |
| Requisitos | Git instalado (`git --version`), editor de texto, terminal |

## Parte 0 — Identificarse (5 min)

Antes del primer commit, cada persona configura su nombre y correo (Git los
graba en cada commit que hagas):

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@correo.com"
```

**Pregunta para el grupo:** ¿por qué creen que Git pide esto y no, por
ejemplo, un nombre de usuario del sistema operativo?

## Parte 1 — Nace el club de lectura (15 min)

Cada participante crea su carpeta de trabajo:

```bash
mkdir club-lectura && cd club-lectura
git init
```

Dentro, un archivo `lista.md`:

```markdown
# Lista de lectura 2026

1. Cien años de soledad — Gabriel García Márquez
```

Primer commit:

```bash
git add lista.md
git commit -m "Arranca la lista con el primer libro"
```

**Punto clave a remarcar:** `git add` no guarda el archivo en el historial
todavía — solo lo prepara. `git commit` es el que efectivamente lo graba.
Muéstralo agregando otro libro y corriendo `git status` antes y después de
cada comando, para que se vea la diferencia.

## Parte 2 — El historial empieza a contar algo (15 min)

Agregar dos libros más, cada uno en su propio commit:

```bash
# Editar lista.md, agregar "2. Rayuela — Julio Cortázar"
git commit -am "Agrega Rayuela"

# Editar lista.md, agregar "3. Ficciones — Jorge Luis Borges"
git commit -am "Agrega Ficciones"
```

Revisar lo hecho:

```bash
git log
git log --oneline
```

**Reto rápido:** corran `git log -p` y anoten qué información nueva aparece
que no estaba en `git log` normal.

## Parte 3 — Probar sin miedo: ramas (20 min)

Alguien propone calificar los libros con estrellas, pero no está seguro de
que el formato le guste al resto. En vez de editar directo:

```bash
git checkout -b formato-estrellas
```

Editar `lista.md` agregando una calificación, por ejemplo:

```markdown
1. Cien años de soledad — Gabriel García Márquez ★★★★★
```

```bash
git commit -am "Prueba de calificación con estrellas"
```

Volver a la rama principal y comprobar que el archivo original sigue intacto:

```bash
git checkout master
cat lista.md   # sin estrellas
```

Si el formato convence al grupo, se integra:

```bash
git merge formato-estrellas
```

**Punto clave:** nadie tuvo que clonar ni copiar nada para "probar" el
cambio. La rama es prácticamente gratis. Esto contrasta con lo que pasaría en
un sistema donde probar algo significa duplicar todo el proyecto a mano.

## Parte 4 — Cuando dos personas editan lo mismo (25 min)

Esta es la parte que la mayoría de los tutoriales básicos evitan, y es
justamente la que más ansiedad genera en el trabajo real. Formen parejas.

Ambas personas parten del mismo commit. Cada una crea su propia rama:

```bash
# Persona A
git checkout -b nota-ana

# Persona B (en otra copia del mismo repo, o simulando por turnos)
git checkout -b nota-luis
```

Ambas editan **la misma línea** del mismo libro, con textos distintos:

```markdown
# nota-ana escribe:
2. Rayuela — Julio Cortázar (recomendado por Ana, ideal para releer)

# nota-luis escribe:
2. Rayuela — Julio Cortázar (aviso: estructura no lineal, cuidado)
```

Cada quien hace commit en su rama. Luego, en `master`:

```bash
git merge nota-ana        # esto entra sin problema
git merge nota-luis        # esto choca
```

Git va a marcar el conflicto directamente en `lista.md`:

```
<<<<<<< HEAD
2. Rayuela — Julio Cortázar (recomendado por Ana, ideal para releer)
=======
2. Rayuela — Julio Cortázar (aviso: estructura no lineal, cuidado)
>>>>>>> nota-luis
```

**Resolución guiada, paso a paso:**

1. Abrir el archivo y decidir: ¿se queda una versión, la otra, o se combinan
   las dos frases en una?
2. Borrar las marcas `<<<<<<<`, `=======`, `>>>>>>>` a mano.
3. `git add lista.md`
4. `git commit` (sin `-m`: Git ya preparó un mensaje que menciona el merge,
   déjenlo o edítenlo)

**Punto clave:** un conflicto de merge no es un error ni una falla del
programa — es Git admitiendo honestamente que no puede decidir por ustedes.
Resolverlo es una decisión humana, no un comando mágico.

## Parte 5 — Mirar atrás sin tocar nada (10 min)

Visualizar cómo se separaron y volvieron a unir las ramas:

```bash
git log --oneline --graph --all
```

Comparar dos commits puntuales:

```bash
git diff <hash-1> <hash-2>
```

Espiar una versión vieja del archivo sin abandonar el estado actual:

```bash
git checkout <hash-viejo> -- lista.md
cat lista.md
git checkout master -- lista.md   # vuelve a la versión actual
```

## Cierre y reto extra (opcional, para quien termine antes)

Deshacer el commit de las estrellas **sin borrar el resto de la historia**:

```bash
git log --oneline   # ubicar el hash del commit de estrellas
git revert <hash>
```

**Pregunta de cierre para el grupo:** ¿qué diferencia hay entre esto y usar
`git reset --hard` sobre ese mismo commit? ¿Cuándo usarían uno y cuándo el
otro?

## Notas para quien facilita

- El error más común en la Parte 2 es olvidar `git add` antes de `commit -am`
  cuando se agregó un archivo *nuevo* (no una edición): `-a` solo incluye
  archivos que Git ya venía siguiendo.
- En la Parte 4, algún grupo va a asustarse al ver las marcas de conflicto.
  Repetir: nada se perdió, ambas versiones siguen accesibles en sus ramas
  hasta que decidan qué hacer.
- Si sobra tiempo, dejar que un grupo provoque un segundo conflicto por su
  cuenta, sin instrucciones — resolverlo sin guía consolida más que seguir el
  guion.
- La Parte 4 es la que más se estira. Si van cortos de tiempo, es la primera
  candidata a recortar o dejar como tarea.

## Resumen de comandos usados

| Comando | Qué hace |
|---|---|
| `git init` | Crea el repositorio |
| `git add <archivo>` | Prepara cambios para el próximo commit |
| `git commit -m "..."` | Graba los cambios preparados |
| `git commit -am "..."` | Prepara y graba en un solo paso (solo archivos ya seguidos) |
| `git log` / `git log --oneline` | Muestra el historial |
| `git checkout -b <rama>` | Crea y cambia a una rama nueva |
| `git checkout <rama>` | Cambia a una rama existente |
| `git merge <rama>` | Integra una rama en la actual |
| `git diff <a> <b>` | Muestra diferencias entre dos puntos del historial |
| `git revert <hash>` | Deshace un commit creando uno nuevo que lo cancela |
