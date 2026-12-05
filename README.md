# cordova-code-website

Sitio web de **cordovacodes.com**. Hoy es el portfolio personal de Diego Córdova Opazo, con
**Sonoria** (app de teoría musical) como novedad principal. El sitio de **Cordova Code Solutions**
se conserva completo en `empresa/`, pero oculto, hasta que existan proyectos o clientes que
justifiquen promoverlo.

## Contexto y decisiones

- **El portfolio es la raíz.** La estrategia de canales de la empresa (`plan-marketing`, en Google
  Drive) prioriza GitHub y LinkedIn antes que una landing de servicios. Mientras no haya casos de
  éxito que mostrar, el dominio sirve mejor como vitrina de proyectos reales que como catálogo.
- **El sitio de la empresa se oculta, no se elimina.** Vive en `empresa/` sin enlaces desde el
  portfolio, con `noindex` y excluido en `robots.txt`. Sigue accesible por URL directa, así que
  puede retomarse sin reconstruirlo. No es un control de acceso: solo evita que se indexe o se
  descubra navegando.
- **HTML/CSS/JS planos, sin build ni framework.** Es un sitio estático simple; se publica tal cual
  en GitHub Pages. La única dependencia externa es Mermaid (CDN), usada solo en
  `empresa/cloud.html`.
- **Un único sistema visual.** Una hoja de estilos compartida (`assets/styles.css`); el tema claro
  vive en las variables de `:root` (paleta Cobalto, la misma que usa Sonoria), de modo que cambiar
  de paleta es editar ese bloque.
- **Sonoria se aloja en este repo** en `/sonoria/`, en lugar de en su propio GitHub Pages: un solo
  dominio y un solo despliegue.

## Estructura

```
cordova-code-website/
├── index.html           Portfolio de Diego: foto, enlaces y Sonoria como novedad destacada
├── proyectos.html       Proyectos personales, enlazan a sus repos en GitHub
├── sonoria/             Build estático de la demo de Sonoria (generado, no se edita a mano)
├── empresa/             Sitio de Cordova Code Solutions (oculto)
│   ├── index.html       Inicio genérico, bifurca a las dos líneas de servicio
│   ├── cloud.html       Cloud & Data Architecture (especialización principal)
│   ├── software.html    Software Solutions y proyecto propio PuntoTV
│   └── perfil.html      Resumen del fundador, stack técnico y enlace a LinkedIn
├── assets/
│   ├── styles.css       Hoja de estilos compartida por todas las páginas
│   ├── script.js        Toggle del menú móvil e init de Mermaid
│   ├── favicon.svg      Ícono de marca
│   ├── og-image.svg     Diseño fuente para preview en redes (ver pendientes)
│   └── img/diego.jpg    Foto del portfolio
├── robots.txt           Excluye /empresa/ de los buscadores
├── CNAME                Dominio de GitHub Pages
└── README.md
```

Cada página repite el mismo `<header>`/`<nav>`/`<footer>` (no hay motor de plantillas): al agregar
una página hay que actualizar la navegación en las demás de su misma carpeta y marcar
`aria-current="page"` en el enlace activo. Desde `empresa/` los recursos compartidos se referencian
como `../assets/`.

## Sonoria

Sonoria vive en su propio repo, [dcordovao/sonoria](https://github.com/dcordovao/sonoria) (React +
Vite + TypeScript). Aquí solo se publica su build, compilado con base `/sonoria/` y con una copia
de `index.html` por módulo, porque GitHub Pages no redirige rutas desconocidas a la app. Para
actualizar la demo, desde `frontend/` en el repo de Sonoria:

```powershell
npm run deploy:cordova -- <ruta a este repo>
```

Después se revisan los cambios y se hace commit y push aquí. Estado actual: entrenador de oído
funcional; análisis de canciones, profesor musical y creador de canciones, próximamente.

## Contenido del portfolio

`index.html` y `proyectos.html` usan primera persona y tono informal; no siguen la voz de marca de
la empresa. Los proyectos listados corresponden a repos reales de `github.com/dcordovao`
(Sonoria, Super-Pong, Game of Life, programación competitiva y este sitio). El contenido de
`empresa/` sí sigue la voz de empresa y el catálogo real de servicios (ver `CLAUDE.md`).

## Pendientes

- Convertir `assets/og-image.svg` a PNG (1200x630): Facebook, LinkedIn y X no renderizan SVG en
  `og:image`. Actualizar `og:image` en las páginas de `empresa/` y agregarla al portfolio, que hoy
  no define previews para redes.
- Reemplazar los íconos de `.project-thumb` por capturas reales de cada proyecto.
- Confirmar qué redes adicionales a LinkedIn y GitHub incluir en el portfolio.
- Reducir `assets/img/diego.jpg` si pesa más de lo necesario para un círculo de 160 px.
- Confirmar la duración típica de una auditoría técnica para la FAQ de `empresa/cloud.html`
  (marcado `TODO(Diego)`).
- Definir si la demo de Sonoria se sirve desde este repo o desde su propio GitHub Pages, para no
  mantener dos copias.
