# Casos de uso - GRI

---

## CU 1: Inicio de sesión en el sistema

**Actores:** Usuario (empleado) registrado y sistema.

**Precondiciones:**  
- El usuario debe estar registrado en el sistema.  
- Debe tener credenciales válidas (nombre de usuario y contraseña).

**Flujo principal:**  
1. El usuario accede a la página de inicio de sesión.  
2. Introduce su nombre de usuario y contraseña.  
3. El sistema valida las credenciales.  
4. Si son correctas, el usuario es redirigido a su cuenta.

**Flujo alternativo:**  
- Si las credenciales son incorrectas, el sistema muestra un mensaje de error y permite intentarlo nuevamente.  
- Después de varios intentos fallidos, el sistema bloquea temporalmente la cuenta.

**Postcondiciones:**  
- El usuario accede exitosamente a su cuenta si las credenciales son válidas.

**Ver:**  [Documento CU1](https://drive.google.com/file/d/1zLxfUQPDyLKiFIQnCASxSGSGTE7-K5KS/view?usp=sharing)

---

## CU 2: Registro de nuevo usuario en el sistema

**Actor:** Empleado de la empresa.

**Precondiciones:**  
- El usuario debe acceder a través de la invitación enviada por mail por la empresa.

**Flujo principal:**  
1. El usuario accede al formulario de registro a través de la invitación recibida por mail.  
2. Completa el formulario y lo envía.  
3. El sistema valida la existencia en la base de datos.  
4. Si no existe, el sistema guarda las credenciales y el usuario recibe un mensaje de éxito.  
5. El usuario es redirigido al inicio de sesión.

**Flujo alternativo:**  
- Si el usuario existe, el sistema muestra un mensaje de error indicando que ya está registrado y sugiere iniciar sesión.

**Postcondiciones:**  
- El usuario queda registrado exitosamente si no había un registro anterior.

**Ver:** [Documento CU2](https://drive.google.com/file/d/1C9UAn0NuLKRRIkiJ_Z_mpbNvH98OkuXT/view?usp=sharing)

---

## CU 3: Carga de reclamo en el sistema

**Actor:** Usuario del sistema.

**Precondiciones:**  
- El usuario debe estar autenticado en el sistema.

**Flujo principal:**  
1. El usuario selecciona la opción "Nuevo reclamo".  
2. El sistema muestra un formulario con los campos:  
   - Tipo de reclamo (departamento)  
   - Descripción  
   - Fecha y hora  
   - Prioridad (alta, media, baja)  
   - Nombre del usuario (completado automáticamente)  
3. El usuario completa todos los campos requeridos.  
4. El usuario presiona el botón "Enviar".  
5. El sistema valida los datos ingresados.  
6. Si los datos son correctos:  
   - Registra el reclamo con estado "Pendiente".  
   - Lo asigna al área correspondiente.  
   - Muestra un mensaje de éxito al usuario.  
   - Redirige al usuario a la pantalla principal.

**Flujos alternativos:**  

**1. Formulario con errores:**  
- Si el usuario deja campos obligatorios vacíos o con errores:  
  - El sistema muestra mensajes de error específicos por cada campo inválido o faltante.  
  - No permite enviar el reclamo hasta que se corrijan los errores.

**2. Cancelación:**  
- Si el usuario presiona el botón "Cancelar":  
  - El sistema cierra el formulario sin guardar ningún dato.  
  - Redirige al usuario a la pantalla principal.

**Postcondiciones:**  
- El reclamo queda registrado y asignado correctamente si los datos fueron válidos.  
- Si se cancela, no se guarda ningún dato.  
- Si hay errores, el sistema no permite el envío hasta corregirlos.

**Ver:** [Documento CU3](https://drive.google.com/file/d/19HdGAY9IZvZkeIIjuUzz-HSu0iVk0BzL/view?usp=sharing)