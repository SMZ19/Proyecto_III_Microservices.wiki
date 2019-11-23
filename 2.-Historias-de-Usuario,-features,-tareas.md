#### Historias de Usuario

1. Como usuario quiero una aplicación web. (HU1)
2. Como usuario quiero que aparezca una tabla de lista de archivos almacenados en DB. (HU2)
3. Como usuario quiero poder descargar y subir archivos y mantener su metadata. (HU3)
4. Como usuario quiero que la aplicacion tenga un componente de autorización y autenticación. (HU4)
5. Como usuario quiero que los archivos se guarden en la base de datos junto con su metadata. (HU5)
6. Como usuario quiero que se comprima los archivos. (HU6)
7. Como usuario queiro que todo corra en Dockers con docker-compose. (HU7)


#### Features
1. Servidor de apache httpd (HU1)
2. Interfaz con React JS (HU1)
3. Subir archivos (HU3)
4. Descargar archivos (HU3)
5. Mantener metadata (HU3 y HU5)
6. Spring boot con Huffman para comprimir archivos (HU6)
7. REST API en NodeJS a partir de XML con lista de usuarios y permisos (HU4)
8. Docker compose para configuración de cluster de containers (HU7)
9. Motor de base de datos MySQL, interacción con Liberty (HU5)

#### Tareas
1. Crear un docker con httpd (HU1)
2. Projecto de React para UI (HU1)
3. Crear Un API con Liberty (HU2)
4. Usar MySQL como motor de base de datos (HU3)
5. Crear a un docker con NodeJs	(HU4)
6. "UI para login y autenticacion con NodeJS" (HU4)
7. Crear dockerfile para construcción de estructura de DB (HU3)
8. Crear un  docker con Spring Boot (HU6)
9. Crea un algoritmo Huffman para el manejo de los archivos (HU6)
10. Comunicar con spring para comprimir los archivos (HU6)
11. Guardar los archivos en la base de datos, junto con su metadata (HU6, HU5, HU3)
12. Script con docker-copose para manjedo de cluster de dockers	(HU7)