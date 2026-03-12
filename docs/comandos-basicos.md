# Comandos básicos de Git

En esta sección se presentan algunos de los **comandos fundamentales de Git**. Estos comandos permiten crear repositorios, gestionar cambios y mantener un historial organizado del proyecto.

---

## git init

El comando **git init** se utiliza para **inicializar un repositorio Git** dentro de un proyecto.  
Cuando se ejecuta, Git crea una carpeta oculta llamada `.git` que contiene toda la información necesaria para el control de versiones.

"Comando"

    ```bash
    git init
    ```

Después de ejecutar este comando, la carpeta actual queda convertida en un repositorio Git y ya se pueden empezar a registrar cambios.

---

## git add

El comando **git add** permite **añadir archivos al área de preparación (staging area)**.  
Esto significa que los cambios quedan listos para ser incluidos en el próximo commit.

"Añadir todos los archivos"

    ```bash
    git add .
    ```

Este comando añade **todos los archivos modificados** al área de preparación.

"Añadir un archivo específico"

    ```bash
    git add nombre-del-archivo
    ```

Esto permite seleccionar únicamente un archivo concreto.

---

## git commit

El comando **git commit** guarda los cambios en el historial del repositorio.  
Cada commit representa un **punto de control del proyecto**, permitiendo volver a versiones anteriores si es necesario.

"Crear un commit"

    ```bash
    git commit -m "Mensaje del commit"
    ```

El mensaje debe describir claramente los cambios realizados.

Consejo:
    Es recomendable escribir **mensajes de commit claros y breves** para facilitar la comprensión del historial del proyecto.

---

## git status

El comando **git status** muestra el estado actual del repositorio.  
Permite saber qué archivos han sido modificados, cuáles están preparados para commit y cuáles aún no están siendo rastreados por Git.

"Consultar estado del repositorio"

    ```bash
    git status
    ```

Este comando es muy útil para revisar los cambios antes de realizar un commit.

---

## git log

El comando **git log** permite ver el historial de commits del repositorio.

"Ver historial de commits"

    ```bash
    git log
    ```

Mostrará información como:

- Identificador del commit
- Autor
- Fecha
- Mensaje del commit

Esto facilita entender la evolución del proyecto a lo largo del tiempo.

---

¡¡¡ ADVERTENCIA !!!

    Evita hacer commits con mensajes genéricos como *"cambios"* o *"update"*.  
    Un buen historial de commits es clave para mantener proyectos profesionales.