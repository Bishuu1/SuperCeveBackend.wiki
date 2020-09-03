# Guía de instalación y uso  
## Para usar el SuperCeveBackend:  
1.- Clonar este repositorio con git clone.  
2.- Haber instalado ya MongoDB https://www.mongodb.com/try/download/community  
3.- Ejecutar MongoDB como servicio y ejecutar la API SuperCeveBackend.  
  
SuperCeveBackend se ejecuta en el puerto 4000.
  
## Para crear el usuario administrador
Para esto se debe enviar una petición tipo POST a la uri localhost:4000/api/Users, para ello sugerimos utilizar los softwares Postman o Insomnia.rest:
  
## Formato de json para crear administrador:  
{  
"CorreoUsuario" : "Correo o nombre de usuario para Administrador",  
"Contraseña": "Contraseña para el Administrador",  
"NivelAcceso": "1"  
}  
