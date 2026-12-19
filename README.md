# Preguntas de QuizLAND

Este repositorio es el **catálogo de preguntas descargables** de QuizLAND.
La app lee `catalogo.json`; en ella, cada quien toca **Mis quizzes → Preguntas nuevas → Buscar** y descarga lo nuevo.
No hace falta sacar otro APK para agregar preguntas.

## Crear el repositorio (una sola vez)

1. Entra a https://github.com/new
2. Nombre: `quizland-preguntas`. Márcalo como **Public** (la app lo lee sin contraseña).
3. Crea el repositorio y usa **Add file → Upload files**. Sube `catalogo.json`, este `README.md` y la carpeta `paquetes` (arrástrala completa).
4. Abre `catalogo.json` en GitHub y toca **Raw**. Ese enlace es el del catálogo, por ejemplo:
   `https://raw.githubusercontent.com/TU-USUARIO/quizland-preguntas/main/catalogo.json`
5. En la app: **Ajustes → Preguntas nuevas → Enlace del catálogo**, pega el enlace.
   Si lo dejas fijo dentro de la app, todos lo tendrán ya puesto (en el código: `src/lib/config.ts`, `DEFAULT_CATALOG_URL`).

## Agregar o cambiar preguntas

Todo se puede hacer desde el navegador del celular, en github.com, con el lápiz ✏️ de cada archivo.

### Un archivo de preguntas (`paquetes/*.txt`)

Usa el mismo formato que **Pegar texto** en la app:

```
# Básico

¿Quién construyó el arca?
*Noé
Moisés
Abraham
David

Jonás estuvo tres días dentro del pez
*V
F

# Avanzado

¿Qué profeta vio un valle de huesos secos? [20s]
*Ezequiel
Isaías
Daniel
```

- El `*` marca la correcta. Escríbela donde quieras: la app mezcla las respuestas.
- `# Básico`, `# Intermedio` y `# Avanzado` cambian el nivel de las preguntas que siguen.
- `[20s]` al final de una pregunta cambia su tiempo.
- También sirve un `.csv` de Excel o Google Sheets con las columnas Pregunta, Correcta, Opción 2, Opción 3, Opción 4, Nivel y Tiempo, o un `.json` exportado desde la app.

### Anotarlo en `catalogo.json`

```json
{
  "id": "biblia-tanda-2",
  "titulo": "Biblia: tanda extra 2",
  "descripcion": "Preguntas de los profetas",
  "categoria": "biblia",
  "version": 1,
  "archivo": "paquetes/biblia-tanda-2.txt",
  "agregarA": "biblia"
}
```

| Campo | Qué es |
|---|---|
| `id` | Nombre único, sin espacios. No lo cambies después. |
| `version` | **Súbelo (1 → 2 → 3…) cada vez que cambies el archivo.** Así la app avisa “Hay actualización”. |
| `agregarA` | Opcional. `biblia`, `cultura`, `cuerpo` o `vida`: las preguntas se suman a ese banco incluido. Sin él, el paquete aparece como un banco aparte. |
| `categoria` | `biblia`, `cultura`, `cuerpo`, `vida`, `otros`, o una nueva. |
| `categoriaNombre` | Solo para una categoría nueva: el nombre que se verá, por ejemplo `"Himnos"`. |

Separa cada paquete con una coma dentro de `"paquetes": [ ... ]`. Si la app dice que el catálogo “no es válido”, casi siempre falta o sobra una coma.

## Notas

- GitHub puede tardar hasta 5 minutos en mostrar un cambio.
- Si corriges una pregunta, la app la trata como nueva para el historial de “ya salió”.
