# Documento del Proyecto: Dinosaur-Hub

**Grupo:** 2 (Turno de mañana)

**Curso Académico:** 2025-2026

**Nombre del Proyecto:** Dinosaur-Hub

**Repositorio:** [https://github.com/Dinosaur-EGC/dinosaur-hub](https://github.com/Dinosaur-EGC/dinosaur-hub)

---

# Apartados del documento

## Indicadores del proyecto

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item Principal | Dificultad |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| [Ayala Díaz, Francisco](https://github.com/sbf6606) | 40 | 49 | 2290 | 12 | 5, 13, 104, 22, 21, 23 | **#70 Upload from ZIP/GitHub** & #104 Evolving into DinosaurHub (Grupal) & CD | H (2) |
| [Corti, Max Cameron](https://github.com/MaxCorti1) | 40 | 19 | 861 | 13 | [6](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/6), [11](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/11), [16](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/16), [17](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/17), [18](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/18), [24](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/24), [30](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/30), [32](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/32), [56](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/56)  | **#100 Trending Datasets** | M (1) |
| [Luque Ruiz, Javier](https://github.com/Javierluqueruiz) | 40 | 44 | 1789 | 27 | [3](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/3),[4](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/4), [20](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/20), [26](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/26), [27](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/27), [28](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/28), [29](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/29), [34](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/34), [35](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/35) | **#72 Shopping Cart** & #104 Evolving into DinosaurHub (Grupal) & CI | M (1) / H (1) |
| [Parrilla Geniz, Nicolás](https://github.com/QHX0329) | 50 | 41 | 1272 | 19 | 7, 9, 10, 19, 33, 43 | **#89 Two-factor authentication(2FA)** & #104 Evolving into DinosaurHub (Grupal) & CI/CD | H (2) |
| [Segura Gómez, Rafael](https://github.com/rafseggom) | 35-40 | 49 | 2456 | 37 | [1](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/1), [2](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/2), [12](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/12), [14](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/14), [15](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/15), [38](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/38), [39](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/39), [41](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/41), [42](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/42), [49](https://github.com/Dinosaur-EGC/dinosaur-hub/issues/49) | **#69 User Profile**, #103 Fakenodo (Grupal) & CI/CD | L (1) / H (1) |
| **TOTAL** | **205-210** | **202** | **8668** | **108** | **40** | Desarrollo de Dinosaur-Hub | **H(4)/M(2)/L(1)** |

**Notas sobre la dificultad:**
* **High (H):** Tareas grupales complejas como la refactorización (#104), la simulación de servicios externos (Fakenodo #103) y funcionalidades como el 2FA.
* **Medium (M):** Funcionalidades core como el carrito, subida de archivos y tendencias.
* **Low (L):** Gestión de perfiles de usuario.

---

## Integración con otros equipos

**No se ha realizado integración con otros equipos**. Esta decisión se tomó para priorizar la autonomía del grupo y mantener una consistencia temática estricta sobre fósiles de dinosaurios, evitando dependencias externas que pudieran desviar el alcance o el diseño de nuestra aplicación.

---

## Resumen ejecutivo

El proyecto "Dinosaur-Hub" se presenta como un sistema integral de gestión y análisis diseñado para trabajar con datasets de fósiles en formato **CSV** (*Comma-Separated Values*). Este formato es un estándar ampliamente utilizado en la tabulación y análisis de datos científicos, proporcionando una base sólida para manejar grandes volúmenes de información paleontológica de manera estructurada e interoperable.

Derivado del proyecto original "UVLHub", desarrollado por DiversoLab, este repositorio *fork* busca ampliar las funcionalidades existentes mientras mantiene un compromiso con la filosofía de ciencia abierta, promoviendo la colaboración y accesibilidad de los datos de investigación.

El objetivo principal de "Dinosaur-Hub" es proporcionar una mejora significativa en la herramienta ya existente desarrollada por DiversoLab. Principalmente, se han abordado cuestiones relacionadas con el diseño de la interfaz, el filtrado avanzado de datasets, el uso de una implementación (**Fakenodo**) que permite trabajar en ausencia de conexión real con su base en línea en Zenodo, así como mejoras sustanciales en el apartado de perfiles y cuentas de usuario.

Además, se ha optimizado el proceso de desarrollo mediante la automatización de pruebas y la integración continua, presente en los flujos de trabajo del proyecto, utilizando herramientas como **GitHub Actions**. Esto no solo mejora la eficiencia del desarrollo, sino que también garantiza la calidad del código en cada iteración antes de su despliegue automático.

Otro aspecto destacado es la mejora en la documentación técnica. En la propia portada del repositorio se incluyen instrucciones que son fundamentales para el entendimiento de los datos que se manejan, así como su estructura y validación. Estos recursos, que se han ampliado respecto al proyecto original, incluyen explicaciones detalladas sobre el formato CSV esperado y las guías de despliegue.

El entorno de desarrollo también ha sido diseñado con un enfoque modular y escalable. Esto permite a los desarrolladores trabajar en un entorno uniforme, donde cada componente del sistema está claramente definido y separado. Gracias a esta modularidad, el proyecto puede adaptarse fácilmente a nuevas necesidades y requisitos, asegurando su relevancia a largo plazo.

El proyecto también aborda el análisis y validación de datos mediante el uso de scripts de procesamiento en Python y librerías de análisis de datos. Estas técnicas permiten identificar errores de formato y calcular métricas de relevancia (como los "Trending Datasets"), mejorando así la calidad y utilidad de los resultados mostrados a la comunidad científica.

La colaboración y el trabajo en equipo han sido fundamentales para el éxito del proyecto. Mediante la utilización de GitHub como plataforma central, los miembros del equipo colaboran de manera eficiente, gestionando tareas a través de **Issues** y un tablero de proyecto (Projects). A diferencia de otros flujos de trabajo, se ha optado por una metodología de integración directa (*Trunk-Based Development*) prescindiendo de *Pull Requests* para agilizar la velocidad de entrega, siempre apoyados por la red de seguridad que proporcionan los tests automáticos. Además, se gestionan proyectos ricos que permiten priorizar, estimar tiempos y organizar lapsos de trabajo de cada *issue*, separando el desarrollo de las correcciones, entre otros aspectos.

---

## Descripción del sistema

**Dinosaur-Hub** es un *fork* del proyecto UVLHub, el cual está basado en el *microframework* **Flask** y se organiza mediante una arquitectura modular (Blueprints) que interconecta las distintas funcionalidades del código. Esta estructura permite desacoplar la lógica de negocio, facilitando el mantenimiento y la escalabilidad.

Primeramente, el **módulo auth** es el que se encarga de todas las funcionalidades relacionadas con la identidad: inicio de sesión, registro de nuevos investigadores y cierre de sesión. Las rutas definidas aquí gestionan el flujo de autenticación completo. En la capa de servicios, *auth* también se dedica a validar que los datos de registro (email, contraseña) cumplan con los requisitos de seguridad y no estén duplicados. Respecto al proyecto base, en *auth* se añadió la funcionalidad de **"Remember me"**, permitiendo que la sesión del usuario persista incluso al cerrar el navegador, y se reforzó la propiedad `is_developer` para diferenciar claramente los privilegios entre cuentas de administración/desarrollo y el público general.

El **módulo dataset** es el núcleo del sistema, encargado de gestionar los conjuntos de datos de fósiles (en formato **CSV**) y sus metadatos asociados. Sus rutas permiten crear datasets, listarlos, subirlos a la plataforma, eliminarlos y descargar los archivos. En la capa de servicios se define la lógica crítica: filtrado de archivos, validación de la estructura de los CSV para asegurar que contienen datos paleontológicos válidos, y operaciones de sincronización con el repositorio externo (Zenodo/Fakenodo). Como cambio significativo respecto a los *Work Items* implementados, se ha refactorizado el proceso de subida para soportar múltiples archivos CSV, se ha añadido la lógica de **"Trending Datasets"** (que calcula la relevancia basada en visualizaciones y descargas) y se ha mejorado la interfaz gráfica de los listados para asimilarla a estándares modernos tipo GitHub.

Una adición fundamental en esta versión es el **módulo cart** (Carrito). Este módulo introduce una lógica de persistencia temporal que permite a los usuarios "recolectar" datasets de diferentes autores mientras navegan por la plataforma. Sus rutas gestionan la adición y eliminación de ítems del carrito, y su servicio principal se encarga de empaquetar todos los archivos CSV seleccionados en un único archivo ZIP para una descarga unificada, mejorando drásticamente la experiencia de usuario frente a la descarga uno a uno.

El **módulo explore** se encarga de la búsqueda avanzada de datasets. Su ruta principal gestiona el motor de búsqueda, el cual ha sido adaptado para filtrar no solo por nombre, sino por metadatos específicos de los fósiles contenidos en los CSV. Su servicio se encarga de limpiar y normalizar los parámetros de búsqueda para evitar conflictos en el repositorio. En esta función, se filtran todos los datasets disponibles en la base de datos y se ordenan según el criterio seleccionado (fecha, tamaño o popularidad).

El **módulo fakenodo** crea un nodo de simulación local. Este servicio permite subir y publicar datasets en un entorno controlado que imita la API de Zenodo, evitando la dependencia de conexión a internet o de las cuotas del servicio real durante el desarrollo. Todas sus funciones emulan los *endpoints* de Zenodo (creación de depósitos, subida de archivos, publicación de DOIs) para que la aplicación funcione en su totalidad de manera aislada.

Los módulos siguientes permiten el funcionamiento transversal de la aplicación. El **módulo profile** gestiona la página de perfil del investigador. Se han ampliado las rutas para permitir no solo la edición de datos personales, sino la visualización pública del perfil de **cualquier usuario**, mostrando un listado centralizado de todos los datasets que dicho investigador ha subido a la plataforma, algo que facilita la trazabilidad de la autoría.

Finalmente, el **módulo public** se encarga de renderizar la página de inicio (*landing page*), mostrando estadísticas globales (total de fósiles, descargas) y destacando los datasets en tendencia. Por su parte, el **módulo hubfile** gestiona el acceso físico y la descarga segura de los archivos almacenados en el servidor o en el sistema de ficheros de Docker, garantizando que solo los recursos autorizados sean accesibles.

### Visión Arquitectónica
Dinosaur-Hub mantiene la arquitectura monolítica modular basada en **Flask (Python)** del proyecto original, utilizando **MariaDB** para la persistencia de datos. Cada funcionalidad principal (Autenticación, Datasets, Perfiles, Carrito) se organiza en módulos independientes, lo que facilita el mantenimiento y la organización del código. Todo el sistema está contenerizado con **Docker**, asegurando que el entorno de ejecución sea idéntico en desarrollo y producción.

### Componentes y Funcionalidades Clave

1.  **Gestión de Datasets (CSV):**
    El sistema permite la subida, validación y almacenamiento de archivos CSV que contienen datos sobre fósiles. Se ha añadido lógica para calcular y mostrar datasets "en tendencia" basándose en su actividad reciente.

2.  **Módulo de Perfil (Profile):**
    Permite a los usuarios registrados consultar y editar su información personal, así como visualizar de forma centralizada todos los datasets que han subido a la plataforma.

3.  **Sistema de Carrito (Cart):**
    Implementa una funcionalidad de almacenamiento temporal (basada en sesión) que permite a los usuarios seleccionar varios datasets de diferentes autores y proceder a su descarga conjunta en un único archivo comprimido.

4.  **Servicio Fakenodo (Simulación):**
    Es un servicio desarrollado para emular los endpoints básicos de la API de Zenodo. Su función es interceptar las peticiones de publicación y devolver respuestas simuladas de éxito o error, permitiendo verificar el flujo completo de la aplicación sin realizar llamadas reales a Internet.

### Cambios Desarrollados Explícitamente
* **Soporte CSV:** Adaptación de la subida de archivos para aceptar y validar formato CSV.
* **Módulo Profile:** Creación de vistas y controladores para la gestión de usuarios.
* **Módulo Cart:** Lógica de negocio para la agrupación y descarga de elementos.
* **Infraestructura CI/CD:** Creación de workflows de GitHub Actions para testing y despliegue.
* **Infraestructura Docker:** Configuración de contenedores y scripts de automatización.

---

## Visión global del proceso de desarrollo

El equipo ha seguido una metodología ágil rigurosa, apoyada en la automatización y la trazabilidad de **GitHub**. El flujo de trabajo estandarizado para cualquier funcionalidad ha sido el siguiente:

1.  **Gestión del Tablero (Projects):**
    Todo comienza creando una **Issue** en el backlog. Se le asigna un responsable, una etiqueta de prioridad y, al comenzar a trabajar, se mueve la tarjeta a la columna **"In Progress"**.

2.  **Creación de Rama (Vinculación):**
    Para asegurar la trazabilidad, la rama de trabajo se crea **directamente desde la interfaz web de GitHub** dentro de la propia Issue. Esto vincula automáticamente la rama con la tarea y la hace nacer desde la rama de integración `trunk`.

3.  **Desarrollo Local:**
    El desarrollador baja la rama a su máquina (`git fetch` y `git checkout`), realiza el código y ejecuta las pruebas unitarias y de interfaz en su entorno Docker local.

4.  **Integración y Merge:**
    Una vez finalizado el trabajo local y pasados los tests:
    * Se hace **Push** al repositorio remoto.
    * Se realiza el merge de la rama de la funcionalidad hacia **`trunk`**.
    * Se comprueba que la integración es correcta y se pasan los tests nuevamente.
    * Finalmente, se hace merge de `trunk` hacia **`main`**.

5.  **CI/CD y Finalización:**
    El merge a `main` dispara los pipelines de Integración Continua (CI). El equipo espera a que los workflows finalicen (pruebas y calidad) y se despliegue en producción. Una vez verificado todo, la Issue se mueve a la columna **"Done"** y se borra la rama de la tarea.

### Ciclo de Vida y Herramientas
1.  **Codificación:** Desarrollo en local utilizando contenedores Docker para aislar dependencias.
2.  **Testing:** Ejecución de pruebas unitarias (`pytest`) y de interfaz (`selenium`) antes de subir cambios.
3.  **Integración Continua (CI):**
    Se ha configurado el workflow `CI.yml` en **GitHub Actions**. Este flujo se dispara automáticamente al realizar un *push* hacia las ramas `main` o `trunk`. Su función es ejecutar la batería de pruebas y comprobar el estilo de código, sirviendo como mecanismo de aviso sobre la salud del código.
4.  **Despliegue Continuo (CD):**
    El despliegue se gestiona mediante el workflow `CD_dockerhub.yml`. Al realizarse un *merge* o *push* directo a la rama `main`, este proceso construye la imagen Docker y la sube al registro público. Posteriormente, un webhook notifica a la plataforma **Render** para que descargue la nueva imagen y reinicie el servicio, haciendo efectivos los cambios en producción automáticamente.

### Ejemplo de Ciclo de Cambio: Cambiar el Favicon
Para ilustrar el proceso, si quisiéramos cambiar el icono de la web (favicon), los pasos serían:

1.  **Issue:** Crear una tarea "Actualizar Favicon" en el tablero.
2.  **Rama:** Crear la rama `chore/update-favicon` desde `develop`.
3.  **Cambio:** Reemplazar el archivo `app/static/img/favicon.ico` por la nueva versión.
4.  **Commit:** `git commit -m "chore: update application favicon"`.
5.  **Push:** Subir la rama al repositorio. GitHub Actions ejecutará el CI (tests).
6.  **Merge:** Al fusionar la rama con `main`, se dispara el CD.
7.  **Despliegue:** GitHub construye la imagen con el nuevo icono, la sube a DockerHub y Render actualiza la web. En unos minutos, el nuevo icono es visible.

---

### Entorno de desarrollo

Para facilitar la colaboración y el despliegue, documentamos dos formas de levantar el entorno: mediante una instalación manual en un entorno virtual (recomendada para desarrollo profundo) y mediante Docker (recomendada para despliegue rápido).

#### Opción A: Instalación Manual (Entorno Virtual)

Esta opción requiere Ubuntu 22.04 LTS o superior y Python 3.12+.

**1. Actualización del sistema e instalación de MariaDB**
Preparamos el sistema e instalamos el gestor de base de datos.
```bash
sudo apt update -y && sudo apt upgrade -y
sudo apt install mariadb-server -y
sudo systemctl start mariadb
sudo mysql_secure_installation
```
*(Durante la configuración segura, aceptar los valores por defecto y establecer la contraseña root como `dinosaurhubdb_root_password`).*

**2. Configuración de la Base de Datos**
Accedemos a la consola de MariaDB (`sudo mysql -u root -p`) e introducimos los siguientes comandos para crear las bases de datos y el usuario:
```sql
CREATE DATABASE dinosaurhubdb;
CREATE DATABASE dinosaurhubdb_test;
CREATE USER 'dinosaurhubdb_user'@'localhost' IDENTIFIED BY 'dinosaurhubdb_password';
GRANT ALL PRIVILEGES ON dinosaurhubdb.* TO 'dinosaurhubdb_user'@'localhost';
GRANT ALL PRIVILEGES ON dinosaurhubdb_test.* TO 'dinosaurhubdb_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

**3. Clonado y Configuración del Entorno**
Clonamos el repositorio y configuramos las variables de entorno base.
```bash
git clone https://github.com/Dinosaur-EGC/dinosaur-hub.git
cd dinosaur-hub
cp .env.local.example .env
# Ignoramos el módulo webhook en local ya que es para producción
echo "webhook" > .moduleignore
```

**4. Entorno Virtual y Dependencias**
Creamos el entorno virtual, lo activamos e instalamos las dependencias (incluyendo Rosemary en modo editable para usar el CLI).
```bash
sudo apt install python3.12-venv
python3.12 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -e ./
```

**5. Inicialización de Datos y Ejecución**
Aplicamos las migraciones, poblamos la base de datos con datos de prueba y levantamos el servidor usando el comando simplificado de Rosemary:
```bash
flask db upgrade
rosemary db:seed
rosemary devrun
```
La aplicación estará disponible en `http://localhost:5000`.

---

#### Opción B: Instalación con Docker

Esta opción encapsula todas las dependencias en contenedores, ideal para probar sin instalar librerías en el host.

**Requisitos:** Docker y Docker Compose.

** Atención: ** Asegurate de no tener arrancado mysql ni mariadb antes de desplegar con Docker:
```bash
sudo systemctl stop mariadb
sudo systemctl stop mysql
```

**1. Configuración de Variables**
Copiamos el fichero de ejemplo específico para Docker.
```bash
cp .env.docker.example .env
```

**2. Ejecución de Contenedores**
Levantamos los servicios (Web, DB, Fakenodo) en segundo plano.
```bash
docker compose -f docker/docker-compose.dev.yml up -d
```
*Nota: Si se han modificado ficheros Dockerfile o requirements, añadir el flag `--build` al comando anterior para reconstruir las imágenes.*

**3. Verificación**
Comprobamos que los contenedores están corriendo correctamente.
```bash
docker ps
```
La aplicación estará disponible en `http://localhost` (puerto 80).

**4. Detener el entorno**
Para parar los contenedores y eliminar los volúmenes (necesario si se quiere reiniciar la base de datos totalmente limpia):
```bash
docker compose -f docker/docker-compose.dev.yml down -v
```
---

### Ejercicio de propuesta de cambio

**Objetivo:** Sustituir el icono de la pestaña del navegador (favicon) por una nueva versión corporativa y desplegar el cambio siguiendo el flujo oficial.

**Pasos detallados:**

1.  **Gestión en Web:**
    * Crear la Issue "Actualizar Favicon" en GitHub y asignar un desarrollador como responsable.
    * Mover a "In Progress".
    * En la barra lateral de la Issue, pulsar en "Create a branch" (dejando `trunk` como origen) para crear la rama `chore/update-favicon`.

2.  **Entorno Local:**
    En la terminal, traemos la nueva rama creada en la web y nos movemos a ella:
    ```bash
    git fetch origin
    git checkout chore/update-favicon
    ```

3.  **Implementación:**
    Sustituimos el archivo de imagen antiguo por el nuevo:
    ```bash
    cp /ruta/nuevo_favicon.ico app/static/img/favicon.ico
    ```

4.  **Verificación Local:**
    Levantamos el entorno para asegurar que el cambio se ve bien y no rompe nada:
    ```bash
    rosemary devrun
    ```

5.  **Envío (Commit & Push):**
    ```bash
    git add app/static/img/favicon.ico
    git commit -m "chore: update application favicon"
    git push origin chore/update-favicon
    ```

6.  **Integración:**
    * Desde la consola local, hacemos **Merge** de `chore/update-favicon` a `trunk`.
    * Si los tests pasan, hacemos **Merge** de `trunk` a `main`.

7.  **Despliegue:**
    Esperamos a que las **GitHub Actions** (CI/CD) terminen exitosamente. Verificamos en la web de producción que el icono ha cambiado y movemos la Issue a **"Done"**.

8. **Borrado de rama:** 
    Limpiamos y borramos la rama que hemos usado para el desarrollo para no entorpecer el desarrollo futuro.

---

### Conclusiones y trabajo futuro

**Conclusiones:**
Dinosaur-Hub ha logrado consolidar una base técnica sólida y profesionalizada. Hemos mejorado el trabajo con módulos diferentes, a integrar CI y CD para cosas realmente útiles, automatizar y a trabajar mejor. Es buena preparación para trabajar en grupo, un poco caos a veces pero ha sido útil.

**Problema:**
1.  **Falta de interés real:** UVLHub es un proyecto muy interesante, eso es un hecho. Pero "meterle mano" a un proyecto ajeno, del que apenas se entiende nada y que está tan avanzado, es desincentivador para los estudiantes, sentimiento que se acrecenta cuando los Work Items los tienes que elegir y no pensarlos (aunque, uniendo ideas, sería imposible pensar un Work Item para un proyecto que no sabes ni de qué va). No se nos ocurre ninguna propuesta para mejorar esto, pero es la sensación que hemos tenido muchos compañeros.

**Propuesta:**
1.  **Flexibilidad en la metodología:** Hay muchas normas. Se entiende que se quiere "sentar" unas bases de trabajo y una metodología de trabajo acorde a la industria y al Open Source, pero te sientes ajeno en tu propio repositorio. Tener que hacer una rama, una issue y 2 merges para cambiar una "/" en una línea que te ha patinado es poner piedras en el camino. Permitir Pull Requests para ver mejor entre todos los cambios, permitir otra metodología de trabajo más laxa o permitir cambios _MUY MENORES_ directamente en _main_ no creemos que sea muy grave. 