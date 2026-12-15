# PORTAFOLIO PERSONAL - SIMON

## DESCRIPCIÓN

Portafolio web desarrollado como proyecto académico durante mi formación técnica laboral en software. Su propósito es presentar mi perfil, trayectoria académica, habilidades y proyectos realizados durante mi proceso de aprendizaje.

## SOBRE MÍ

Hola, mi nombre es Simon. Soy estudiante de secundaria y de formación técnica laboral en software.

Actualmente estoy fortaleciendo mis conocimientos en programación, especialmente en C#, bases de datos MySQL, desarrollo web y lógica de programación.

Me interesa el desarrollo de aplicaciones y la creación de soluciones que permitan organizar información y facilitar diferentes procesos.

Mi objetivo es continuar aprendiendo, adquirir experiencia y mejorar mis habilidades como desarrollador de software.

## FORMACIÓN ACADÉMICA

| Período | Formación | Aprendizaje |
|---|---|---|
| 2026 | Educación secundaria | Fortalecimiento de conocimientos académicos, razonamiento y resolución de problemas. |
| Febrero de 2026 - Actualidad | Formación técnica laboral en software | Fundamentos de programación, lógica, desarrollo de aplicaciones y bases de datos. |

## HABILIDADES Y TECNOLOGÍAS

- C#: desarrollo de aplicaciones de escritorio y manejo de formularios.
- MySQL: creación, consulta y administración de bases de datos.
- HTML5: construcción y organización de páginas web.
- CSS3: diseño visual y adaptación de páginas web.
- PSeInt: desarrollo de algoritmos y lógica de programación.

## PROYECTOS ACADÉMICOS

### 1. Sistema de gestión de pacientes y citas médicas

Tecnologías utilizadas: C#, Windows Forms y MySQL.

Objetivo: desarrollar una aplicación que permita organizar la información de pacientes y administrar sus citas médicas.

Aporte: implementación de formularios para registrar, consultar y gestionar información, junto con la conexión a una base de datos.

Resultado: aplicación académica que permite practicar el desarrollo de interfaces y la gestión de información mediante MySQL.

Evidencia del proyecto:

![Sistema de gestión de pacientes y citas médicas](img/citas-medicas.webp)

### 2. Sistema de gestión de equipos de fútbol

Tecnologías utilizadas: C# y MySQL.

Objetivo: desarrollar una aplicación para registrar y consultar información de equipos de fútbol.

Aporte: creación de formularios para gestionar datos como nombre del equipo, ciudad, número de jugadores, director técnico y valor del equipo.

Resultado: aplicación académica que permite poner en práctica la conexión con bases de datos y la gestión de registros.

Evidencia del proyecto:

![Sistema de gestión de equipos de fútbol](img/equipos-futbol.png)

Evidencia de la base de datos:

![Registros de equipos en MySQL](img/equipos-base-datos.png)

## PRESENTACIÓN PERSONAL

El portafolio incluye un archivo multimedia con una presentación personal en la que describo mi proceso de formación, mis conocimientos y mis proyectos académicos.

Archivo multimedia: media/presentacion.mp4

## INSTALACIÓN Y USO DEL PROYECTO

### 1. Descargar el proyecto

1. Ingresar al repositorio de GitHub:
   https://github.com/simonlopezmontoya-cyber/simon-portafolio

2. Hacer clic en el botón verde Code.

3. Seleccionar Download ZIP.

4. Esperar a que termine la descarga.

5. Buscar el archivo ZIP descargado y extraer su contenido en una carpeta.

### 2. Abrir el proyecto

1. Ingresar a la carpeta extraída.
2. Buscar el archivo index.html.
3. Hacer doble clic sobre index.html.
4. El portafolio se abrirá en el navegador predeterminado.

También se puede abrir la carpeta desde Visual Studio Code y ejecutar el archivo index.html utilizando una extensión de servidor local.

### 3. Utilizar el portafolio

- Utilizar el menú de navegación para recorrer las diferentes secciones.
- Consultar la información académica y las habilidades.
- Revisar los proyectos y sus evidencias visuales.
- Reproducir el archivo multimedia de presentación.
- Dirigirse al formulario de consulta.
- Seleccionar un proyecto y un tema de interés.
- Presionar el botón de envío para visualizar la información seleccionada en consulta.html.

### 4. Consideraciones

El proyecto funciona como un sitio web estático. No requiere instalar bases de datos ni configurar un servidor para visualizar el portafolio y probar el formulario demostrativo.

## FORMULARIO DE CONSULTA

El sitio cuenta con un formulario que permite seleccionar uno de los proyectos académicos y un tema de interés.

La información se envía mediante el método GET a la página consulta.html, donde se presenta la información seleccionada.

Este formulario tiene una finalidad demostrativa y no almacena información en una base de datos.

### FUNCIONAMIENTO DEL MÉTODO GET

Ejemplo de consulta:

?proyecto=pacientes&tema=interfaz

proyecto=pacientes: identifica el sistema de gestión de pacientes y citas médicas.

tema=interfaz: identifica el tema de diseño de interfaz seleccionado.

### FUNCIONAMIENTO DEL MÉTODO POST

El método POST permite enviar información en el cuerpo de una solicitud HTTP, sin mostrar los valores como parámetros de la dirección web.

Para almacenar esos datos sería necesario implementar un servidor que recibiera la información, validara los datos y realizara las operaciones necesarias para guardarlos en una base de datos.

## ESTRUCTURA DEL PROYECTO

```text
simon-portafolio/
│
├── index.html
├── consulta.html
├── estilos.css
├── README.md
├── LEEME.txt
│
├── img/
│   ├── citas-medicas.webp
│   ├── equipos-futbol.png
│   └── equipos-base-datos.png
│
└── media/
    └── presentacion.mp4
