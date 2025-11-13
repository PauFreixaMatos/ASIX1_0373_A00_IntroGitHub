# ASIX1_0373_A00_IntroGitHub 
## Repositorio del Curso 2025-2026 ASIX1
### Mi primera toma de contacto con GitHub
#### Alumno: Pau Freixa Matos

---

## 📘 Introducción

Este repositorio forma parte de la asignatura **Llenguatges de marques i sistemes de gestió d'informació (0373)** del ciclo **ASIX1 (Administración de Sistemas Informáticos en Red)**.  
Aquí se documentan todos los contenidos explicados en clase, incluyendo **Git, GitHub, Markdown y HTML**, organizados como apuntes teóricos y prácticos.

---

## 🧩 1. GIT — Control de versiones

### ¿Qué es Git?
Git es un sistema de **control de versiones distribuido**, que permite registrar los cambios realizados en los archivos de un proyecto, coordinar el trabajo entre varias personas y mantener un historial de versiones.

### Comandos básicos de Git

| Comando | Descripción |
|----------|--------------|
| `git init` | Inicializa un nuevo repositorio local |
| `git add .` | Añade todos los archivos al área de preparación |
| `git commit -m "mensaje"` | Guarda los cambios con un mensaje descriptivo |
| `git status` | Muestra el estado del repositorio |
| `git log` | Muestra el historial de commits |
| `git clone URL` | Clona un repositorio remoto en local |
| `git push` | Envía los cambios al repositorio remoto |
| `git pull` | Descarga y fusiona cambios del remoto |
| `git branch` | Lista o crea ramas nuevas |
| `git merge` | Fusiona ramas |

### Flujo básico de trabajo
1. Crear o clonar un repositorio.
2. Realizar modificaciones en el código.
3. Añadir los cambios con `git add`.
4. Guardarlos con `git commit`.
5. Subirlos a GitHub con `git push`.

---

## 🧭 2. GITHUB — Plataforma de alojamiento y colaboración

### ¿Qué es GitHub?
**GitHub** es una plataforma basada en la web que permite **almacenar, compartir y colaborar** en proyectos controlados por Git.  
También permite crear **GitHub Pages** para alojar sitios web estáticos.

### Pasos para crear un repositorio
1. Iniciar sesión en [https://github.com](https://github.com)  
2. Hacer clic en **New Repository**
3. Introducir un nombre (por ejemplo: `ASIX1_0373_A00_IntroGitHub`)
4. Elegir visibilidad **Pública**
5. Añadir un archivo `README.md`
6. Subir el proyecto o clonarlo en local con GitHub Desktop o CLI


## 🔄 Sincronización local y remota

### 💻 Desde Git Bash o CMD




git remote add origin https://github.com/usuario/nombre-repo.git
git push -u origin main

### 🖥️ Desde GitHub Desktop
1. Abrir el proyecto
2. Hacer Commit to main
3. Pulsar Push origin


## ✍️ 3. MARKDOWN — Lenguaje de marcas ligero

### ¿Qué es Markdown?
Markdown es un **lenguaje de marcas** que permite **dar formato al texto** de manera sencilla mediante símbolos. Los archivos Markdown tienen la extensión `.md`.

---

### 🔹 Niveles de encabezados
Se pueden crear **6 niveles de títulos** usando el símbolo `#`:


# Encabezado 1
## Encabezado 2
### Encabezado 3
#### Encabezado 4
##### Encabezado 5
###### Encabezado 6

# 🔹 Texto en negrita, cursiva y combinaciones

**negrita**
__negrita__
*cursiva*
_cursiva_
__*negrita y cursiva*__

# 🔹 Listas ordenadas y desordenadas

1. Elemento 1
2. Elemento 2
   - Sub-elemento
   - Otro sub-elemento
3. Elemento 3


# 🔹 Enlaces e imágenes
[Visitar página oficial de Markdown](https://markdown.es/ "Manual oficial")

![Texto alternativo](./img/captura_markdown.jpg "Ejemplo de imagen")

# 🔹 Bloques de código

Para mostrar código usamos tres comillas invertidas:

<p>Esto es un párrafo</p>

# 🔹 Tablas

| Jugador     | Equipo       | País      |
|------------|-------------|----------|
| Messi      | Inter Miami | Argentina|
| Lewandowski| FC Barcelona| Polonia  |
| Mbappé     | Real Madrid | Francia  |


### ¿Qué es Markdown?

Markdown es un **lenguaje de marcas** que permite **dar formato al texto** de manera sencilla mediante símbolos. Los archivos Markdown tienen la extensión .md. 

### Estructura básica de un documento HTML


<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Título de la página</title>
</head>
<body>
  <h1>Encabezado principal</h1>
  <p>Esto es un párrafo</p>
</body>
</html>

## Principales etiquetas HTML

| Etiqueta        | Significado   | Ejemplo                                                                      |
| --------------- | ------------- | ---------------------------------------------------------------------------- |
| `<h1>`-`<h6>`   | Encabezados   | `<h2>Subtítulo</h2>`                                                         |
| `<p>`           | Párrafo       | `<p>Texto aquí</p>`                                                          |
| `<a>`           | Enlace        | `<a href='index.html'>Inicio</a>`                                            |
| `<img>`         | Imagen        | `<img src='img/foto.jpg' alt='Imagen'>`                                      |
| `<ul>` / `<ol>` | Listas        | `<ul><li>Item</li></ul>`                                                     |
| `<table>`       | Tablas        | `<table><tr><td>Dato</td></tr></table>`                                      |
| `<audio>`       | Audio         | `<audio controls><source src="audio/ejemplo.mp3" type="audio/mpeg"></audio>` |
| `<form>`        | Formularios   | `<form>…</form>`                                                             |
| `<footer>`      | Pie de página | `<footer>© 2025</footer>`                                                    |

## 🧠 6. Conclusión

Gracias a este proyecto he aprendido a:

- Usar **Git** para controlar versiones.
- Publicar proyectos en **GitHub Pages**.
- Crear documentación en **Markdown**.
- Diseñar páginas **HTML** estructuradas.
- Organizar un repositorio profesional con documentación y ejemplos.

---

📅 Curso 2025-2026
✏️ Autor: Pau Freixa Matos
🏫 Módulo: 0373 — Llenguatges de marques i sistemes de gestió d'informació
👨‍🏫 Profesor: Alberto de Santos Ontoria