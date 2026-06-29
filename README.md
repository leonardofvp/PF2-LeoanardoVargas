# Mundial AI Landing Comparison

Proyecto academico para comparar dos landing pages generadas por agentes de desarrollo usando un unico prompt inicial.

## Datos del estudiante

- Alumno: Leonardo Vargas
- Tema elegido: Copa Mundial de futbol
- Agente 1: Codex (OpenAI)
- Modelo agente 1: modelo free / plan gratuito
- Agente 2: Cursor
- Modelo agente 2: modelo free / plan gratuito

## Deploy unificado

Link de Vercel:

Pendiente: pegar aqui el enlace despues de desplegar.

La portada principal es `index.html` y contiene tres accesos:

1. Prompt utilizado.
2. Landing Page generada por Codex.
3. Landing Page generada por Cursor.

## Prompt exacto utilizado

```text
Actua como un agente senior de desarrollo frontend. Tu tarea es crear de forma autonoma una landing page estatica, responsive y visualmente profesional para una experiencia digital sobre la Copa Mundial llamada "Mundial Experience".

Objetivo:
Construir una landing page completa que pueda abrirse directamente en el navegador y que cumpla todos los requisitos visuales y estructurales indicados. Debes tomar decisiones de diseno, contenido y estructura sin pedirme confirmaciones intermedias, salvo que exista un bloqueo tecnico real.

Contexto:
La landing page formara parte de una comparativa academica entre dos agentes de desarrollo. El mismo prompt se ejecutara en dos agentes distintos, por lo que el resultado debe demostrar autonomia, buena organizacion del codigo y cumplimiento preciso de la consigna.

Requisitos obligatorios de contenido:
1. Cabecera con logo o nombre del sitio y menu de navegacion.
2. Hero section con titulo impactante, texto de apoyo y boton CTA.
3. Seccion "Sobre nosotros" o descripcion del proyecto.
4. Seccion de servicios, beneficios o caracteristicas principales.
5. Seccion de testimonios o resenas de clientes.
6. Formulario de contacto maquetado visualmente, sin backend.
7. Footer con enlaces a redes sociales.

Requisitos de diseno:
- Tema: Copa Mundial de futbol, celebracion global, estadios, equipos, aficionados y tecnologia.
- Estetica moderna, clara y profesional.
- Diseno responsive para mobile, tablet y desktop.
- Buena jerarquia visual, contraste legible y espaciado consistente.
- Incluir elementos visuales relacionados con futbol o mundial, sin depender de backend.
- Evitar una pagina generica: el contenido debe sentirse especifico del evento mundialista.

Requisitos tecnicos:
- Usar HTML, CSS y JavaScript solo si es necesario.
- Mantener el proyecto simple y facil de desplegar en Vercel.
- Organizar los archivos de manera clara.
- No usar funcionalidades que requieran servidor.
- Agregar comentarios solo donde ayuden a entender una decision importante.

Criterios de exito:
- La pagina debe verse terminada, no como wireframe.
- Todas las secciones obligatorias deben estar presentes.
- Los links de navegacion deben llevar a las secciones correspondientes.
- El formulario debe estar maquetado con campos de nombre, email, asunto o interes y mensaje.
- El CTA debe ser visible y coherente con la propuesta.
- El resultado debe poder ser evaluado sin modificar codigo manualmente.

Entrega:
Genera todos los archivos necesarios para ejecutar la landing page. Al finalizar, resume brevemente que archivos creaste y como abrir el proyecto.
```

## Capturas de pantalla

Agregar las capturas finales despues de abrir el sitio o desplegarlo:

- `screenshots/codex.png`
- `screenshots/cursor.png`

## Como abrir localmente

Abrir la carpeta del proyecto con VS Code y ejecutar `index.html` con Live Server, o abrir `index.html` directamente en el navegador.

## Como desplegar en Vercel

1. Subir esta carpeta a un repositorio de GitHub.
2. En Vercel, importar el repositorio.
3. Framework Preset: Other.
4. Build Command: dejar vacio.
5. Output Directory: dejar vacio o usar la raiz del proyecto.
6. Publicar y copiar el link en este README.
