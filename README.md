# Proyecto de Operaciones CRUD con MongoDB y Python

Este proyecto es un Notebook de Jupyter (`MONGO_Project1_DannaC.ipynb`) que demuestra cómo realizar operaciones básicas CRUD (Crear, Leer, Actualizar, Eliminar) en una base de datos NoSQL utilizando **Python** y **PyMongo**.

El proyecto gestiona una base de datos de estudiantes, permitiendo interactuar con los registros a través de un menú interactivo directamente desde la consola del Notebook.

## Interacción con MongoDB Atlas y MongoDB Compass

### Experiencia de Desarrollo y Configuración

Trabajar con **MongoDB** en este proyecto resultó ser una experiencia sumamente fluida y accesible. Desde el primer momento, el proceso de configurar el entorno y establecer la conexión con la base de datos fue muy intuitivo. Seguir las instrucciones para generar la cadena de conexión (*Connection String*) y configurar las reglas de acceso en **MongoDB Atlas** consistió en pasos muy sencillos y guiados, lo que permitió tener el clúster operando en la nube de forma rápida y sin contratiempos.

Además, la integración en paralelo con **MongoDB Compass** enriqueció enormemente el flujo de trabajo. Establecer la conexión en Compass requirió apenas pegar el mismo enlace que se usó en el código de Python, brindando así un entorno visual al instante donde explorar, administrar y validar las operaciones fue sumamente fácil y eficiente. En términos generales, interactuar con el ecosistema de MongoDB (tanto Atlas como Compass) fue una experiencia destacable por lo amigable, práctica y libre de complicaciones.

### Detalles Técnicos de la Implementación

El proyecto está diseñado para funcionar en la nube utilizando el ecosistema de MongoDB de la siguiente manera:

### 1. MongoDB Atlas (Base de Datos en la Nube)
- **Alojamiento:** Los datos no se guardan localmente, sino que están alojados en un clúster en la nube proporcionado por **MongoDB Atlas**.
- **Conexión:** La aplicación de Python se conecta al clúster de Atlas mediante una cadena de conexión (Connection String) `mongodb+srv://...` utilizando la librería `pymongo`.
- **Estructura Data:** El código crea (o se conecta a) una base de datos llamada `BD_CursoMongo` y una colección específica llamada `Estudiantes`. Todas las operaciones CRUD ejecutadas en el menú de Python se reflejan instantáneamente en este clúster de Atlas.

### 2. MongoDB Compass (Interfaz Gráfica)
- **Visualización y Gestión:** Mientras el código de Python maneja la lógica, **MongoDB Compass** se utiliza como la herramienta gráfica (GUI) para interactuar visualmente con la base de datos.
- **Verificación de Datos:** Puedes conectar tu MongoDB Compass al mismo clúster de Atlas utilizando la misma URI de conexión del script. Esto te permite verificar en tiempo real cómo los datos cambian cuando añades, editas o eliminas un estudiante desde el Notebook.
- **Análisis Rápido:** Compass facilita la visualización clara de los documentos JSON/BSON, permitiendo exportar (por ejemplo, a CSV), ejecutar consultas complejas de manera visual y entender la estructura de los datos sin necesidad de programar.

## Requisitos

- Python 3
- Librería `pymongo` (Junto con `dnspython` para resolver las URIs de Atlas)

Puedes instalar las dependencias con:
```bash
pip install --upgrade pymongo
```

## Funcionalidades del Menú Interactivo

Al ejecutar el script completo, se desplegará un menú interactivo con las siguientes opciones:

1. **Insertar estudiante:** Permite añadir un nuevo documento con `nombre`, `edad` y `carrera`.
2. **Listar estudiantes:** Trae todos los documentos de la colección `Estudiantes` y los imprime en consola.
3. **Actualizar edad:** Busca a un estudiante por su nombre y actualiza su edad utilizando `$set`.
4. **Eliminar estudiante:** Borra el documento de un estudiante específico basado en su nombre.
5. **Salir:** Termina la ejecución del programa.
