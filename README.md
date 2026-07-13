# CarHaVoz

Sitio web del proyecto nacional de investigación **CarHaVoz** (ref. `PID2023-152984OB-I00`), dedicado al análisis de alteraciones del habla en personas con síndrome de Williams y síndrome de Smith-Magenis mediante herramientas biométricas.

El proyecto se desarrolla en colaboración entre la Universidad Politécnica de Madrid, la Universidad Rey Juan Carlos, la Universidad Autónoma de Madrid y la Universidad Complutense de Madrid.

La aplicación web está configurada para publicarse en [GitHub Pages](https://sa-bio.github.io/CarHaVoz/).

## Contenido del sitio

- Presentación del proyecto CarHaVoz y de sus instituciones colaboradoras.
- Carrusel con los miembros del equipo y enlaces a sus perfiles académicos.
- Información y capturas de **HablApp**, la aplicación para recoger muestras de voz a distancia.
- Enlace de descarga de HablApp para Android; la versión para iOS figura como próxima.
- Selección de publicaciones científicas relacionadas.
- Información sobre privacidad, tratamiento de datos y finalidad de la investigación.
- Descarga del cuestionario, el deber de informar y la guía de firma.
- Formulario de contacto protegido mediante hCaptcha.
- Diseño adaptable, navegación por anclas y desplazamiento suave.

## Tecnologías

| Área | Tecnología |
| --- | --- |
| Interfaz | React 18 |
| Servidor y compilación | Vite 5 |
| Estilos | Tailwind CSS 3, PostCSS y Autoprefixer |
| Componentes | Material UI 7 y Emotion |
| Interacciones | Preline |
| Carrusel y galería | yet-another-react-lightbox |
| Desplazamiento | Lenis |
| Calidad de código | ESLint |
| Publicación | GitHub Pages (`gh-pages`) |

## Requisitos

- [Node.js](https://nodejs.org/) `18.x` o `20.x` en adelante. Vite 5 no admite Node 19.
- npm, incluido con Node.js.
- Conexión a Internet para instalar dependencias y utilizar Google Fonts, hCaptcha, Web3Forms y los enlaces externos del sitio.

Para comprobar las versiones instaladas:

```bash
node --version
npm --version
```

En Windows PowerShell, si la política de ejecución bloquea `npm.ps1`, utiliza `npm.cmd` en lugar de `npm`:

```powershell
node --version
npm.cmd --version
```

## Instalación y ejecución local

Todos los comandos deben ejecutarse desde la carpeta que contiene `package.json`. En la estructura local actual del repositorio:

```powershell
cd D:\Proyectos\CarHaVoz\CarHaVoz
npm.cmd install
npm.cmd run dev
```

Tras arrancar Vite, abre la URL que aparece en la terminal. Debido a la ruta base configurada para GitHub Pages, normalmente será:

```text
http://localhost:5173/CarHaVoz/
```

En macOS, Linux o una terminal donde `npm` no esté bloqueado:

```bash
npm install
npm run dev
```

`npm install` solo es necesario la primera vez, cuando se modifica `package.json` o `package-lock.json`, o cuando no existe `node_modules`. Para una instalación reproducible basada exactamente en el archivo de bloqueo puede utilizarse `npm ci`.

> **Importante:** no se debe usar la extensión **Live Server / Go Live** de Visual Studio Code. El proyecto contiene JSX y depende del procesamiento de Vite, por lo que debe iniciarse con `npm run dev` o `npm.cmd run dev`.

## Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo de Vite con recarga en caliente. |
| `npm run build` | Genera la versión de producción en `dist/`. |
| `npm run preview` | Sirve localmente el contenido ya compilado de `dist/`. |
| `npm run lint` | Analiza los archivos JavaScript y JSX con ESLint. |
| `npm run deploy` | Compila y publica `dist/` en la rama de GitHub Pages mediante `gh-pages`. |

En PowerShell se puede sustituir `npm` por `npm.cmd` en cualquiera de ellos.

## Compilación de producción

```bash
npm run build
npm run preview
```

La compilación genera `dist/`, carpeta ignorada por Git. La vista previa conserva la ruta base `/CarHaVoz/`.

## Estructura del proyecto

```text
CarHaVoz/
├── public/
│   └── assets/               # Imágenes, iconos y documentos PDF públicos
├── src/
│   ├── components/           # Secciones y componentes React
│   ├── App.jsx               # Composición de la página
│   ├── main.jsx              # Punto de entrada de React y carga de Preline
│   ├── index.css             # Directivas de Tailwind y estilos globales
│   └── slides.js             # Configuración auxiliar de imágenes
├── index.html                # Documento HTML base
├── package.json              # Dependencias y scripts npm
├── package-lock.json         # Versiones resueltas de las dependencias
├── vite.config.js            # Configuración de Vite y ruta base
├── tailwind.config.js        # Tema, fuentes, colores y plugins de Tailwind
├── postcss.config.js         # Tailwind y Autoprefixer para PostCSS
└── .eslintrc.cjs             # Reglas de ESLint
```

### Componentes renderizados

`src/App.jsx` monta las siguientes secciones en este orden:

| Componente | Responsabilidad |
| --- | --- |
| `LenisScroll` | Configura el desplazamiento suave y las anclas. |
| `Navbar` | Navegación fija, menú adaptable y lógica de tema. |
| `Header` | Cabecera y resumen del proyecto. |
| `Colaboradores` | Carrusel del equipo investigador. |
| `HablApp` | Descripción, tiendas, ventajas y galería de la aplicación móvil. |
| `Papers` | Publicaciones relacionadas y enlaces externos. |
| `PrivacyPolicy` (`PP.jsx`) | Documentos descargables y apartados de privacidad desplegables. |
| `Contact` | Formulario de contacto con hCaptcha y Web3Forms. |
| `Footer` | Pie de página. |

También existen componentes heredados o alternativos (`About`, `CarHaVoz`, `CarHaVoz2`, `Services` y `Work`) que actualmente no se renderizan.

## Recursos e integraciones externas

- Los recursos estáticos se guardan en `public/assets` y se referencian desde la interfaz mediante `/assets/...` o `./assets/...`.
- El formulario envía los datos directamente desde el navegador a `https://api.web3forms.com/submit`.
- hCaptcha se carga dinámicamente desde `https://js.hcaptcha.com`.
- Las fuentes Outfit y Ovo se obtienen de Google Fonts.
- Los artículos y perfiles académicos enlazan a sitios externos.
- La ficha de Android enlaza a Google Play.

No hay un backend propio ni variables de entorno configuradas en este repositorio. La clave pública de Web3Forms y la clave de sitio de hCaptcha están incluidas en el componente de contacto; si se cambia de cuenta o dominio deben actualizarse en `src/components/Contact.jsx`.

## Despliegue en GitHub Pages

La publicación está preparada para el repositorio `SA-BIO/CarHaVoz`:

- `homepage` apunta a `https://SA-BIO.github.io/CarHaVoz`.
- Vite usa `base: "/CarHaVoz/"`.
- `npm run deploy` ejecuta primero la compilación y después publica `dist/` con `gh-pages`.

Con permisos de escritura sobre el repositorio y Git correctamente autenticado:

```bash
npm run deploy
```

Si el proyecto se publica bajo otro nombre de repositorio o dominio, deben revisarse tanto `homepage` en `package.json` como `base` en `vite.config.js`.

## Estado de las comprobaciones

Comprobado sobre el estado actual del repositorio:

- `npm run build`: correcto; genera la aplicación de producción.
- `npm run lint`: pendiente de corrección. ESLint informa actualmente de 21 errores relacionados con imports y variables sin usar, validación de propiedades de `ItemColapse` y el uso de `require` en `tailwind.config.js`.

Estos errores de lint no impiden la compilación actual, pero conviene resolverlos antes de exigir el lint en integración continua.

## Resolución de problemas

### npm no encuentra `package.json`

El comando se ha ejecutado desde una carpeta incorrecta. Sitúate en la carpeta del proyecto:

```powershell
cd D:\Proyectos\CarHaVoz\CarHaVoz
```

### PowerShell bloquea `npm.ps1`

Ejecuta la variante de Windows sin modificar la política de ejecución:

```powershell
npm.cmd install
npm.cmd run dev
```

### `vite` no se reconoce como comando

Faltan las dependencias locales. Instálalas y vuelve a iniciar el servidor:

```bash
npm install
npm run dev
```

### La página no aparece en `/`

La aplicación usa la ruta base `/CarHaVoz/` para GitHub Pages. Abre la dirección completa que muestra Vite, normalmente `http://localhost:5173/CarHaVoz/`.

### El formulario o el captcha no funcionan

Comprueba la conexión a Internet, los bloqueadores de contenido del navegador y que las claves configuradas en `src/components/Contact.jsx` sigan activas y autorizadas para el dominio utilizado.

## Contribución

Antes de entregar cambios:

```bash
npm run build
npm run lint
```

Mantén los recursos públicos en `public/assets`, los componentes en `src/components` y actualiza este README si cambian los comandos, integraciones o requisitos del proyecto.

## Licencia, ciencia abierta y evaluación responsable

En consonancia con los principios de [CoARA](https://coara.eu/agreement/the-agreement-full-text/) y la [Declaración de San Francisco sobre la Evaluación de la Investigación (DORA)](https://sfdora.org/read/), el proyecto promueve la difusión abierta y la evaluación responsable de sus resultados. Se reconoce la diversidad de contribuciones y productos de investigación —publicaciones, software, metodologías, conjuntos de datos y actividades de impacto social— y se prioriza su calidad, contenido, reproducibilidad y contribución científica y social, evitando utilizar métricas de revista como sustituto de la valoración del trabajo.

Siempre que las obligaciones éticas, legales, contractuales y de protección de datos lo permitan, los resultados del proyecto se harán accesibles y reutilizables mediante repositorios adecuados, de acuerdo con los principios de ciencia abierta y FAIR.

Salvo que se indique expresamente otra licencia o titularidad, los materiales publicados en este repositorio se distribuyen bajo la licencia [Creative Commons Atribución-NoComercial-CompartirIgual 4.0 Internacional (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es). Esta licencia permite compartir y adaptar los materiales siempre que:

- se reconozca adecuadamente la autoría y se indique si se han realizado cambios;
- no se utilicen con fines comerciales; y
- cualquier material derivado se distribuya bajo la misma licencia.

La licencia no se aplica a materiales de terceros identificados como tales ni concede derechos sobre marcas, logotipos o elementos sujetos a otros permisos. Los datos personales, clínicos, biométricos y las grabaciones de voz tampoco forman parte del material abierto y estarán sujetos en todo momento al consentimiento informado, los protocolos éticos aplicables y la normativa de protección de datos.
