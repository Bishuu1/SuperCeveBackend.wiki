# **Guía de instalación y uso**  

## Para usar el SuperCeveBackend:  

1.- Clonar este repositorio con git clone.  
2.- Haber instalado ya MongoDB https://www.mongodb.com/try/download/community  
3.- Ejecutar MongoDB como servicio.  
4.- Instalar los módulos necesarios con npm install.  
4.- Ejecutar SuperCeveBackend desde la terminal con el comando npm start.  
  
SuperCeveBackend se ejecuta en el puerto 4000 de forma predeterminada, pudiendo acceder a la plataforma desde la uri http://localhost:4000/
  
## Para crear el usuario administrador  
  
Para crear **administradores** desde la API SuperCeveBackend se deben enviar una petición HTTP REST, para esto sugerimos utilizar Postman o Insomnia app.  
  
### Formato de json para crear administrador:
  
{  
	"CorreoUsuario" : "_Correo o nombre de usuario para Administrador_",  
	"Contraseña": "_Contraseña para el Administrador_",  
	"NivelAcceso": "1"  
}