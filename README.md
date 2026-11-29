
# Mi Primer Proyecto Android

# 1 Descripcion del proyecto

Mi Primer Proyecto Android es una aplicación móvil desarrollada en Android Studio como parte de mi proceso de aprendizaje en desarrollo de aplicaciones para dispositivos Android en Courseraen Coursera

La La aplicación muestra una pantalla de bienvenida con fondo personalizado, mensaje de bienvenida y botón.de entrada. Está diseñado para adaptarse a distintos idiomas, tamaños y orientaciones de pantalla.

# 2 Objetivo

Aplicar los conocimientos fundamentales de programacion Android mediante el desarrollo de una interfaz gráfica adaptable, multilingüe y con recursos visuales personalizados

# 3 Tecnologias utilizadas

- Android Studio
- Java
- XML
- Gradle
- ConstraintLayout
- Android Emulator
- Nine-Patch
- Git
- GitHub

# 4 Caracteristicas principales

# 41 Soporte multilingüe

La aplicacion adapta automáticamente sus textos según el idioma configurado en el dispositivo

| Idioma | Bienvenida | Boton |
|---|---|---|
| Español | Bienvenido | Entrar |
| Inglés | Welcome | Enter |
| Francés | Bienvenue | Entrer |
| Alemán | Willkommen | Betreten |

Los recursos de traduccion se encuentran organizados en las carpetas:

- values
- values-en
- values-fr
- values-de

# 42 Imagen Nine-Patch

Se implemento una imagen de fondo Nine-Patch (9png), que permite redimensionar determinadas regiones de la imagen y conservar las proporciones del personaje Android

El recurso se encuentra ubicado en la carpeta drawable-xhdpi

# 43 Diseño adaptable

La interfaz utiliza ConstraintLayout para facilitar su adaptacion a diferentes dimensiones y orientaciones de pantalla

Se realizaron pruebas de visualizacion en:

- Teléfonos moviles
- Tabletas
- Televisores Android
- Orientacion vertical
- Orientacion horizontal

Las pruebas de tabletas y televisores se realizaron mediante la vista previa de Android Studio

# 44 Accesibilidad

Se personalizo el boton de entrada mediante un recurso drawable XML, incorporando un fondo azul oscuro y texto blanco para mejorar el contraste y la legibilidad

# 5 Configuracion técnica

| Parámetro | Valor |
|---|---|
| Lenguaje principal | Java |
| Version de la aplicacion | 10 |
| Minimum SDK | API 24 |
| Compile SDK | API 37 |
| Target SDK | API 37 |
| Compatibilidad del codigo Java | Java 11 |
| Emulador utilizado | API 36 |

# 6 Instalacion y ejecucion

1 Clonar o descargar este repositorio
2 Abrir el proyecto en Android Studio
3 Instalar los componentes del SDK requeridos
4 Sincronizar las dependencias de Gradle
5 Seleccionar un emulador o dispositivo Android compatible
6 Ejecutar la aplicacion mediante la opcion Run

# 7 Pruebas realizadas y Evidencias de funcionamiento

- Compilacion e instalacion de la aplicacion
- Verificacion del idioma español
- <img width="507" height="875" alt="01_espanol" src="https://github.com/user-attachments/assets/b8306983-ad6b-41cb-9d18-68b371678069" />
- Verificacion del idioma inglés
- <img width="1783" height="952" alt="02_ingles" src="https://github.com/user-attachments/assets/0d433d0b-2f85-4b0e-8361-195fbfc31d34" />
- Verificacion del idioma francés
- <img width="372" height="827" alt="03_frances" src="https://github.com/user-attachments/assets/45fc0caf-0242-4e41-9bff-dde983dde5fe" />
- Verificacion del idioma alemán
- <img width="602" height="907" alt="04_aleman" src="https://github.com/user-attachments/assets/a99a285f-08c8-4ead-b8d7-749fd217d349" />
- Adaptacion a diferentes tamaños de pantalla
- <img width="485" height="856" alt="05_horizontal" src="https://github.com/user-attachments/assets/271bae96-6b5f-4c60-aab2-72ecaff1a88a" />
- Rotacion vertical y horizontal en el emulador
- <img width="485" height="856" alt="05_horizontal" src="https://github.com/user-attachments/assets/896c6bca-3cbd-4e12-b9f3-ac2ea07a3ed0" />
<img width="1783" height="932" alt="08_televisor" src="https://github.com/user-attachments/assets/724ce0bc-b33e-45ab-887e-9ae40a302838" />
<img width="1758" height="922" alt="07_tableta" src="https://github.com/user-attachments/assets/ad48cab3-5be9-43fa-a035-aadf8bbb377e" />
- Verificacion del fondo Nine-Patch
  <img width="1853" height="935" alt="06_nine_patch" src="https://github.com/user-attachments/assets/27ac404f-9ed8-43f0-bfda-b69342dc8feb" />
- Mejora del contraste del boton
<img width="1797" height="1016" alt="09_boton_contraste_final" src="https://github.com/user-attachments/assets/f345ec56-203d-4b35-843f-ed07940fcfdf" />


En esta seccion se incorporarán las capturas de pantalla correspondientes a las pruebas realizadas durante el desarrollo del proyecto

# 8 Control de versiones

Se utilizo Git y GitHub para gestionar el codigo fuente, registrar los cambios y trabajar con ramas independientes

# 9 Conclusiones

El El desarrollo de este proyecto me permitió entender las bases para crear interfaces gráficas en Android Studio, administrar recursos y la interconexion de las aplicaciones.

También aprenderá en la práctica a usar Git y GitHub para gestionar y publicar proyectos de desarrollo de software

