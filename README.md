<div align="center">

<a href="https://eidan210.github.io/portafolio-junior/">
  <img src="docs/assets/banner.svg" alt="Lista de tareas, rama a rama" width="100%"/>
</a>

<br/>

![Python](https://img.shields.io/badge/Python-3-B23C17?style=for-the-badge&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-3_ramas-B23C17?style=for-the-badge&logo=git&logoColor=white)
![Sin dependencias](https://img.shields.io/badge/dependencias-ninguna-B23C17?style=for-the-badge)

**El mismo programa en tres etapas, cada una en su rama.**<br/>
Script único, funciones y módulos.

[El problema](#el-problema) ·
[Tecnologías](#tecnologías) ·
[Funciones clave](#funciones-clave) ·
[Evidencias](#evidencias) ·
[Instalación y uso](#instalación-y-uso) ·
[Aprendizajes](#aprendizajes)

</div>

---

## Sobre el proyecto

Ejercicio de **Git** sobre un programa de consola en **Python** que gestiona una lista de tareas. El mismo código evoluciona en tres etapas, cada una en su propia rama: un **script único** (`main`), una versión con **funciones** (`funciones`) y una versión separada en **módulos** (`modulos`). El código base original está en [`ejercicio-git`](https://github.com/Eidan210/ejercicio-git).

![Ejecución de la versión modular en la terminal](docs/modulos.webp)

<img src="docs/assets/flow.svg" alt="Ramas main, funciones y modulos" width="100%"/>

## El problema

Un script que lo hace todo dentro de un solo bucle funciona, pero es difícil de leer, probar y mantener. El ejercicio consistía en refactorizarlo paso a paso sin perder la versión anterior, usando **ramas** para aislar cada etapa y practicar `branch`, `switch` y `pull`.

## Tecnologías

| Tecnología | Para qué se usa |
| :--- | :--- |
| **Python 3** | Menú de consola, listas, funciones y módulos con `import`. |
| **Git y GitHub** | Una rama por etapa del refactor, y `git pull` para traer cambios del remoto. |

## Funciones clave

<img src="docs/assets/features.svg" alt="Menú, agregar, editar y eliminar tareas" width="100%"/>

<details>
<summary><b>Ver el detalle</b></summary>

- **Menú de 4 opciones:** agregar, editar, eliminar y salir.
- **Agregar** tareas con mayúscula inicial y preguntar si se quiere añadir otra.
- **Editar** una tarea buscándola por su texto (en `modulos`, con mensaje de confirmación).
- **Eliminar** comprobando antes que la tarea existe (en `modulos`, con opción de eliminar otra).

</details>

### Las tres etapas

| Rama | Archivos | Qué cambia |
| :--- | :--- | :--- |
| `main` | `codigo_base.py` | Todo en un único bucle `while`. Incluye la nota de `git pull`. |
| `funciones` | `funciones_git.py` | Cada operación pasa a su función (`agregar_tarea`, `editar_tarea`, `eliminar_tarea`, `menu`). |
| `modulos` | `Modulos_git.py`, `agregar.py`, `editar.py`, `eliminar.py` | Un módulo por operación y un punto de entrada con `if __name__ == "__main__"`. |

## Evidencias

La captura de arriba es una ejecución real de la rama `modulos`: agrega, edita y elimina una tarea.

Historial real del repositorio:

```mermaid
gitGraph
    commit id: "código base (tipo test)"
    branch funciones
    commit id: "funciones separadas"
    branch modulos
    commit id: "un módulo por operación"
    checkout main
    commit id: "nota de git pull"
```

## Instalación y uso

Requiere Python 3:

```bash
git clone https://github.com/Eidan210/ejercicios-git-.git
cd ejercicios-git-
python codigo_base.py            # etapa 1 (main)

git switch funciones
python funciones_git.py          # etapa 2

git switch modulos
python Modulos_git.py            # etapa 3
```

## Aprendizajes

- **Usar ramas para versionar etapas** de un refactor y poder volver a cualquiera de ellas.
- **Refactorizar paso a paso:** de un bucle monolítico a funciones y de ahí a módulos con responsabilidades separadas.
- **Organizar un paquete de Python:** imports entre módulos y punto de entrada con `__main__`.
- **Pendiente para la próxima iteración:** validar que la opción sea un número entre 1 y 4 (la condición actual usa `and` y nunca se cumple) y evitar el `ValueError` al editar una tarea que no existe.

<div align="center">
<br/>
<sub>Desarrollado por <b>Eidan Alexander Carreño</b> (<a href="https://github.com/Eidan210">@Eidan210</a>) · <a href="https://eidan210.github.io/portafolio-junior/">Ver mi portafolio</a></sub>
</div>
