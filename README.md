# mustcal 2026

Página web de un festival de música inventado, hecha como proyecto integrador individual. La idea es que una persona pueda enterarse de quién toca y a qué hora, ver cuánto cuestan las entradas y dejar apartados sus boletos sin salir de la página.

Todos los artistas del proyecto son ficticios.

**Página publicada:** https://TU-PROYECTO.vercel.app

**Repositorio:** https://github.com/TU-USUARIO/TU-REPOSITORIO

---

## De dónde viene este proyecto

mustcal empezó como una página sencilla con la información del festival: los artistas, los horarios, los precios y un formulario para reservar. En esta segunda etapa la rehíce casi por completo. Le cambié el diseño, le agregué varias funciones nuevas y la publiqué en Internet para que cualquiera pueda abrirla.

## Qué se puede hacer en la página

Estas son las funciones que agregué en esta etapa:

- **Animación al hacer scroll.** Las secciones y tarjetas aparecen poco a poco cuando llegas a ellas, en lugar de salir todas de golpe. Lo hice con la Intersection Observer API.
- **Cuenta regresiva.** Debajo del título principal se ve cuántos días, horas, minutos y segundos faltan para el festival. Se actualiza cada segundo.
- **Total a pagar en tiempo real.** Al cambiar el tipo de entrada o la cantidad de boletos, el total se recalcula solo. También hay un código de descuento: `MUSTCAL15` da 15% menos.
- **Resumen antes de confirmar.** Al darle a "Revisar reserva" sale una ventana tipo recibo con tus datos y el total. Ahí puedes editar o confirmar.
- **Filtro de artistas por género.** Hay botones de Pop, Indie, Electrónica y Rock para ver solo los artistas que te interesan.
- **Historial de reservas.** Cada reserva confirmada se guarda en una tabla. Se puede eliminar una por una, limpiar todo el historial y filtrar por año.
- **Validaciones.** El formulario no deja avanzar si el nombre está vacío o tiene menos de 3 letras, si el correo no es válido o si no elegiste ningún boleto.
- **Diseño responsive.** Se ve bien en computadora, tableta y celular.
- **Temas de color.** Hay un botón flotante con seis paletas. La que elijas se queda guardada para la próxima vez.

## Tecnologías

- HTML5
- CSS3 (variables, grid, flexbox, media queries)
- JavaScript sin librerías ni frameworks
- `localStorage` para guardar el historial y el tema
- Google Fonts (Plus Jakarta Sans y Syne)
- Git y GitHub para el control de versiones
- Vercel para publicarla


Decidí dejar el CSS y el JavaScript dentro del mismo `index.html` para que el proyecto fuera fácil de subir y de publicar.

## Cómo probarla en tu computadora

No hay que instalar nada.

1. Descarga el repositorio con el botón **Code > Download ZIP**, o clónalo:
   ```
   git clone https://github.com/TU-USUARIO/TU-REPOSITORIO.git
   ```
2. Abre la carpeta y haz doble clic en `index.html`. Se abre en tu navegador.
3. Si usas Visual Studio Code, también puedes abrirla con la extensión Live Server.

Hace falta conexión a Internet solo para que carguen las tipografías de Google Fonts. Sin conexión la página funciona igual, nada más que con una letra de respaldo.

## Cómo se publicó

Conecté este repositorio con mi cuenta de Vercel y la publicación se hace sola: cada vez que subo un cambio a GitHub, Vercel actualiza la página. No usa ningún comando de compilación porque es HTML, CSS y JavaScript sin más.

## Cosas que conviene saber

- **Los datos se guardan en tu navegador, no en un servidor.** Las reservas del historial viven en el `localStorage` de cada persona. Eso significa que cada visitante ve solo las suyas, no se comparten entre dispositivos y se borran si limpias los datos del navegador. Es suficiente para este proyecto, pero en uno real harían falta una base de datos.
- **Las reservas son de práctica.** No se envía ningún correo ni se cobra nada.
- **Las imágenes tienen que conservar su nombre exacto.** Vercel distingue mayúsculas y minúsculas, así que `R.jpg` no es lo mismo que `r.jpg`.

## Lo que me gustaría mejorar

- Guardar las reservas en una base de datos en la nube para que no dependan de un solo navegador.
- Agregar inicio de sesión para que cada persona tenga su propio historial.
- Revisar cómo se muestran en el historial los textos que escribe el usuario, para hacerlo más seguro.

## Autor

**eliel**

Proyecto escolar, 2026.
