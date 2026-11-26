# Demo: publica un portal con IA

Esta demo prepara un portal estático sobre la historia de la inteligencia artificial para publicarlo desde el IDE web de InsightBloom. El archivo `index.html` se puede abrir localmente o copiar al workspace del IDE.

## Qué vas a mostrar

1. Codex adapta el portal a una idea del público.
2. En otro chat, Codex hace una tutoría breve sobre aprendizaje automático y aprendizaje profundo.
3. El IDE web previsualiza y publica `index.html` como página temporal.

## Preparar el IDE web

Haz estos pasos antes de la charla para comprobar el acceso:

1. Abre el IDE web dentro de un evento activo de InsightBloom.
2. Confirma que el workspace está iniciado y que aparece **Publicar página temporal**.
3. Crea `index.html` en el workspace y copia allí el archivo de esta carpeta.
4. Abre la vista previa y comprueba que el portal carga completo.

El publicador de páginas requiere un `index.html` en la raíz del workspace. La publicación es estática, aislada y temporal. No necesita `package.json`, dependencias, servidor ni acceso a Internet desde el sandbox. La duración depende de la configuración del evento.

## Demo en vivo de diez minutos

Deja abierta la vista del IDE web con el `index.html` base ya copiado en el workspace. En Codex, abre este repositorio como workspace de **Construcción**. Abre un segundo chat de **Tutoría** y pega el prompt de la sección siguiente.

### Minuto 0 a 1: encargo de construcción

En **Construcción**, pide una mejora concreta y pequeña. Por ejemplo:

> En `recursos/portal-ia-tu-sabes/index.html`, adapta la pregunta final y añade una breve nota que conecte el portal con el uso de IA que proponga el público. Conserva el resto del contenido y el diseño adaptable. No añadas dependencias, JavaScript, formularios, iframes ni recursos externos. Devuelve solo el fragmento HTML actualizado y explica dónde pegarlo.

Codex propondrá un cambio pequeño. Pega el fragmento en la sección correspondiente del `index.html` abierto en el IDE web y guarda el archivo. Así la audiencia verá la propuesta de Codex reflejada en el portal que InsightBloom va a publicar.

### Minuto 1 a 4: tutoría simultánea

En **Tutoría**, pega este prompt:

> Ayúdame a distinguir aprendizaje automático de aprendizaje profundo. Haz una pregunta a la vez y espera mi respuesta. Si me equivoco, da una pista breve y permite un segundo intento. No reveles la solución antes del intento. Después, pídeme clasificar una red de muchas capas entrenada con vibraciones de un motor y justificar la respuesta en una frase. Responde en español y usa lenguaje claro.

Pide a la audiencia una respuesta. Si hace falta, da como pista: «¿Qué relación expresa la palabra rama?».

### Minuto 4 a 7: revisar el portal

1. Guarda el `index.html` actualizado en el IDE web.
2. Abre la vista previa y revisa la pregunta final personalizada a partir de la propuesta de la audiencia.
3. Comprueba en móvil o reduce el ancho de la ventana para mostrar el diseño adaptable.
4. Pide al público que resuelva el reto de comprensión del portal.

### Minuto 7 a 10: publicar y cerrar

1. En el IDE, pulsa **Publicar página temporal**.
2. Copia la URL que devuelve InsightBloom y ábrela en una pestaña nueva.
3. Explica que se publicó una instantánea estática aislada del workspace.
4. Cierra con dos comprobaciones: «¿Qué tarea delegamos?» y «¿Cómo revisamos el resultado?».

Si la sala no tiene habilitado el permiso de publicación, muestra la vista previa del IDE y el mismo `index.html` en el navegador. Confirma el permiso con la organización del evento antes de presentar.

## Publicación manual sin cambios

Si quieres usar el portal tal como está, copia `index.html` al workspace del IDE, guarda y pulsa **Publicar página temporal**. No publiques el repositorio completo: InsightBloom necesita que `index.html` esté en la raíz del workspace. La página temporal se puede revocar desde el panel del IDE.

## Notas del archivo

- Un solo archivo HTML con estilos integrados.
- Sin JavaScript, bibliotecas, fuentes ni imágenes externas.
- Usa `<details>` para revelar respuestas sin depender de scripts.
- No incluye formularios ni incrusta contenido externo.
- Está pensado como material didáctico y se puede editar durante el taller.
