# Sistema GRI - Gestor de Reclamos Internos

## 1. Descripción general del sistema

El sistema **GRI (Gestor de Reclamos Internos)** está diseñado para centralizar y administrar los reclamos de los usuarios dentro de una organización.  

El flujo de trabajo comienza cuando un **Usuario** genera un **Reclamo**, que es gestionado por un **Agente** de un área específica. El sistema permite seguir el estado del reclamo a través de un historial, y una vez que el reclamo es resuelto, el usuario lo califica para finalizar el proceso.

---

## 2. Entidades

**USUARIOS:** Representa a la persona que genera el reclamo.  
- **Atributos:** nombre, apellido, email, área, rol, password.  


**RECLAMOS:** Representa el reclamo o incidencia en sí mismo.  
- **Atributos:** descripción, fechaHora, agente,usuario, resolución, prioridad, calificación.

**HISTORIAL_ESTADO_RECLAMO:** Almacena los diferentes estados por los que pasa un reclamo.  
- **Atributos:** estado,acciones, fechaHora, reclamo.
---

## 3. Relaciones

- **Genera:** Conecta USUARIOS con RECLAMOS.  
  - Un Usuario puede generar uno o varios Reclamos.  
  - Un Reclamo es generado por un único Usuario.

- **Califica:** Conecta USUARIOS con RECLAMOS.  
  - Un Usuario puede calificar uno o varios Reclamos.  
  - Un Reclamo puede o no ser Calificado por un único Usuario (el que lo generó).

- **Atiende:** Conecta USUARIOS con RECLAMOS.  
  - Un Usuario con rol de Agente puede Atender uno o varios Reclamos.  
  - Un Reclamo es Atendido por un único Agente.

- **Inicia:** Conecta RECLAMOS con HISTORIAL_ESTADO_RECLAMO.  
  - Un Reclamo puede Iniciar y tener múltiples entradas en el historial, reflejando su progresión a través de diferentes estados y acciones  
  - Una entrada en el Historial de Estado de Reclamo corresponde a un único evento de un Reclamo.

---

## 4. Flujo de Procesos y Almacenamiento en Base de Datos

1. **Registro de Usuario:**  
   - Un usuario se registra ingresando sus datos: nombre, apellido, área, email y password.  
   - Estos datos se almacenan en la tabla `usuario`.  
   - **Tabla involucrada:** `usuario`

2. **Asignación de rol de Agente:**  
   - Un administrador asigna el rol de agente a un usuario existente.  
   - La información se refleja en los campos `rol` de `usuario`. 
   - **Tablas involucradas:** `usuario`

3. **Generación de Reclamo:**  
   - Un Usuario crea un reclamo, ingresando descripción y prioridad.  
   - El reclamo se guarda en la tabla `reclamo` con referencia al usuario que lo generó.  
   - El reclamo queda en un estado inicial (ej. "Recibido").
   - **Tabla involucrada:** `reclamo`

4. **Asignación de Reclamo:**  
   - Un Usuario con rol de Agente busca y atiende el Reclamo para empezar a gestionarlo.  
   - **Tabla involucrada:** `reclamo`

5. **Gestión y cierre del reclamo:**  
   - El Agente atiende el reclamo hasta registrar su resolución, actualizando su estado como resuelto.(Dentro del alcance: solo actualiza estado y acciones)  
   - **Tablas involucradas:** `reclamo`, `historial_estado_reclamo`(fuera del alcance)

6. **Calificación del Reclamo:**  
   - Una vez resuelto, el Usuario califica el reclamo, cerrando el proceso.(fuera del alcance)
   - **Tabla involucrada:** `reclamo`

---

## Diagrama de Entidad Relación
![DER-SistReclamos (2)](https://github.com/user-attachments/assets/522eddb4-8caf-4b52-b66e-0a997a91495a)

## Modelo Relacional
![Relacional](https://github.com/user-attachments/assets/291e6a01-55e2-4285-86a2-8ef217ab4af4)

## Script de la Base de Datos
https://drive.google.com/file/d/1RXYUxZ7mhE0wnkOXf2T_YDIaMM5lIwP8/view?usp=sharing 

