# Practica-GitHub

**Natalio Cortés González**

## Qué es Git y qué es GitHub

Git es un *sistema de control de versiones* que se instala en tu ordenador para ir guardando el historial de cambios de un proyecto, y funciona perfectamente sin conexión a internet.

GitHub es una plataforma web en la nube donde subes tus proyectos para tener una copia de seguridad, enseñarlos o trabajar en equipo con otras personas.

La diferencia principal es que Git trabaja de forma local dentro de tu equipo, mientras que GitHub es un servicio en internet que aloja y sincroniza esos repositorios.

## Glosario

| Término | Qué es |
| :--- | :--- |
| **Repositorio** | La carpeta de un proyecto junto con todo su historial de versiones y cambios. |
| **Commit** | Una captura o foto del estado del proyecto en un momento concreto, acompañada de un mensaje descriptivo. |
| **Clone** | Descargar por primera vez un repositorio desde GitHub a tu ordenador manteniendo la conexión entre ambos. |
| **Push** | Enviar a GitHub los commits que has guardado previamente en tu ordenador. |
| **Pull** | Descargar a tu ordenador los cambios nuevos que se hayan subido a GitHub. |
| **Rama (branch)** | Una línea de desarrollo paralela que permite probar cosas nuevas sin estropear la versión principal (`main`). |
| **Merge** | La acción de unir los cambios realizados en una rama dentro de otra. |
| **.gitignore** | Un archivo de texto donde indicas qué ficheros o carpetas no quieres que Git rastree ni suba nunca. |

## El ciclo de trabajo

1. Modificas o creas los archivos del proyecto en tu editor.
2. Seleccionas los cambios que quieres incluir en la siguiente versión (hacer *stage*).
3. Guardas esa versión en el historial de tu ordenador con un mensaje claro (hacer *commit*).
4. Subes los cambios guardados a la nube para que estén en GitHub (hacer *push*).

> Guardar un cambio con commit solo lo deja registrado en tu equipo; hasta que no haces push, el proyecto en GitHub sigue sin actualizarse.

## Comandos que he usado

```bash
git --version
git config --global user.name "Natalio Cortés"
git config --global user.email "nataliocortesgonzalez@gmail.com"
git config --global init.defaultBranch main
git config --list
```

* `git --version`: Comprueba si Git está instalado en el sistema y muestra su número de versión.
* `git config --global user.name`: Configura el nombre de autor con el que se firmarán todos tus commits.
* `git config --global user.email`: Asocia tu correo electrónico (el mismo de GitHub) a tus cambios locales.
* `git config --global init.defaultBranch main`: Establece `main` como el nombre por defecto para la rama principal al crear repositorios.
* `git config --list`: Muestra por pantalla toda la configuración actual de Git para verificar que se ha guardado bien.

## Mi repositorio

![Mi repositorio](img/captura-repo.png)

## Qué me ha costado más

Al principio me costó un poco diferenciar que guardar un cambio en el editor y hacer un commit no significa que ya esté subido a internet, además de acostumbrarme a dejar siempre una línea en blanco en Markdown para que las listas y las tablas no se desconfiguren.

## Lista de comprobación

- [x] Crear la cuenta de GitHub y activar la verificación en dos pasos
- [x] Configurar mi nombre y correo en Git desde la terminal de Debian
- [x] Crear el repositorio con README, .gitignore y licencia MIT
- [x] Subir la captura de pantalla a la carpeta `img/`
- [ ] Clonar el repositorio en Debian usando VS Code
- [ ] Trabajar con ramas y resolver un conflicto

## Enlaces

* [Mi perfil de GitHub](https://github.com/nataliocortesdonana)
* [Documentación oficial de Git](https://git-scm.com/doc)
