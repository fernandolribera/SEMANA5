    1. Funcionalidad de autenticación:  Se implementó un sistema de login y logout seguro, donde:
    * se accede a rutas si hay sesión activa, 
    * Se controla cuando las credenciales son inválidas o la sesión expira
    * Se permiten reintentos si falla el acceso

    2. Cookies y sesión segura:
    * Se configuró la cookie de sesión de forma segura, con nombre definido, HttpOnly, Secure, SameSite, soporte de withCredentials, protección contra CSRF/XSRF, 
    y regeneración de sesión después del login

    3. Arquitectura & calidad de código:
    * Se implementó seguridad y orden en la app con servicios, interceptor y guard en Angular, arquitectura por capas con inyección de dependencias en .NET, 
    nombres claros, sin secretos en el código y manejo centralizado de estados.

    4. UX y validación de formulario:
    * campos verificados en tiempo real, mensajes claros, botón submit deshabilitado hasta que todo esté correcto, accesible con y redirección después del login

    5. Errores, pruebas y respuestas HTTP:
    * control en cliente y servidor, respuestas HTTP correctas (200/401/403/400) y con pruebas (unitarias o Postman).

    6. Entregables y documentación
    * Pasos para correr Angular y .NET
    * Variables de entorno
    * Archivos .http o colección Postman
    * Estructura clara del repositorio

    
