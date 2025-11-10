# login_cesar
# Login César — Sistema de Registro y Inicio de Sesión con Cifrado

## Descripción
Este proyecto es una aplicación web sencilla que permite **registrar e iniciar sesión de usuarios**, almacenando sus datos en una base de datos **MySQL**.  
Las contraseñas se generan automáticamente utilizando el **algoritmo de cifrado César**, combinando el **nombre completo del usuario** y el **mes de nacimiento**.

Desarrollado con:
- **Node.js** y **Express** para el backend  
- **MySQL** como base de datos  
- **Nodemailer** para el envío de correos  
- **HTML + CSS** para las interfaces de usuario  

---

## Funcionalidades principales
- Registro de nuevos usuarios  
- Generación automática de contraseña cifrada  
- Envío de correo electrónico con las credenciales  
- Inicio de sesión con validación en base de datos  
- Página de bienvenida personalizada  

---

## Cómo ejecutar el proyecto

1. Clona este repositorio o descarga los archivos.  
2. Abre la carpeta en **Visual Studio Code**.  
3. Instala las dependencias necesarias:
   ```bash
   npm install express body-parser mysql2 nodemailer
