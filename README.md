# menu-cafeteria-base

Repositorio base de la prueba práctica de Git de recuperación (módulo de Despliegue de Aplicaciones Web, IES Ramón Arcas Meca). Contiene la web «Menú semanal de la cafetería» y el material auxiliar que se usa durante la prueba.

> Este fichero es solo informativo: **no lo copies** a tu repositorio de trabajo. El enunciado de la prueba es el documento que te ha entregado el profesorado.

## Contenido

| Elemento | Qué es |
|---|---|
| `index.html`, `css/`, `img/` | La web estática. Es lo único que se publica. |
| `examen/` | Material auxiliar de la prueba. **No forma parte de la web.** |
| `examen/conflicto/` | Fichero que se usa en la parte del conflicto. |
| `examen/pipeline/` | Plantilla del workflow de GitHub Actions. |

## Indicaciones para trabajar correctamente

**Fork y clon**
- Haz el fork desde tu cuenta de GitHub con el botón **Fork** de este repositorio, y clona **tu fork**, nunca este repositorio.
- El fork es solo tu fuente de ficheros: no trabajes ni hagas commits en él. Tu repositorio de trabajo es otro, independiente, con su propio historial.
- No abras Pull Requests hacia este repositorio. Los Pull Requests de la prueba se abren siempre contra el `main` de **tu propio** repositorio.

**Copiar ficheros entre repositorios**
- Cada repositorio tiene su propia carpeta `.git`. No copies la del fork al repositorio de trabajo.
- Ubuntu distingue mayúsculas de minúsculas, y los comodines del terminal (`*`) **no incluyen** ficheros ni carpetas ocultas (los que empiezan por punto).
- Antes de hacer commit, ejecuta `git status` y comprueba que añades solo lo que quieres. Si te equivocas antes de confirmar, es más fácil deshacerlo que después.

**Ramas y publicación**
- Comprueba en qué rama estás (`git branch`) antes de modificar o confirmar nada.
- Publicar una rama nueva requiere indicar el remoto y la rama la primera vez. Comprueba con `git remote -v` que cada alias apunta al servicio correcto (GitHub o GitLab).
- Después de publicar, revisa en la web del servicio que la rama o el commit aparecen. No des por hecho que está subido.

**Conflictos**
- Un fichero con marcas `<<<<<<<`, `=======` y `>>>>>>>` está sin resolver, aunque el editor deje de mostrarlas en color. Elimina las tres marcas y deja solo la línea final correcta.
- Tras resolver, comprueba el contenido del fichero antes de confirmar.

**GitHub Actions y Pages**
- GitHub Pages debe estar configurado con origen **GitHub Actions** antes de lanzar el workflow; si no, el trabajo de despliegue falla.
- La carpeta de workflows debe estar exactamente en `.github/workflows/` (es una carpeta oculta: créala si no existe).
- El workflow se ejecuta al publicar `main`. Si falla, abre la ejecución en la pestaña **Actions** y lee el registro del paso que ha fallado: indica el motivo.
- El workflow comprueba el contenido de tu repositorio. Si el trabajo `test` falla, el despliegue no se ejecuta.

**Seguridad y capturas**
- No muestres tokens, contraseñas ni claves en capturas ni en el terminal grabado.
- Si Git te pide credenciales, usa un token personal de acceso, no tu contraseña.
- Todos los repositorios de la prueba deben ser **públicos**.
