# Docker

## Instalación

* Documentación: https://docs.docker.com/
* Tutorial: https://www.youtube.com/watch?v=3E_6kNUfTEs
* Descarga: https://hub.docker.com/editions/community/docker-ce-desktop-windows/

## Tutoriales
* Pelado Nerd: https://www.youtube.com/watch?v=CV_Uf3Dq-EU
* Albert Coronado: https://www.youtube.com/watch?v=cr2in3rHqRY

## Comandos frecuentes de Docker

* docker create crea un contenedor pero no lo comienza.
* docker run crea y comienza un contenedor en una operación.
* docker rm borra un contenedor.
* docker start comienza un contenedor si se cayó o salió.
* docker stop detiene un contenedor.
* docker ps muestra los contenedores corriendo.
* docker logs obtiene logs de un container.
* docker ps -a muestra todos los contenedores corriendo y detenidos.
* docker images muestra todas las imágenes.
* docker build crea imagen de un Dockerfile.
* docker rmi remueve una imagen.

## Troubleshooting
Windows 10
Si el usuario no tiene permisos(se muesta el error The current user is not in the 'docker-users' group. Add yourself to the 'docker-users' group and then log out and back in to Windows.) ejecutar:

net localgroup docker-users carpeta\NOMBRE_DE_USUARIO /add
