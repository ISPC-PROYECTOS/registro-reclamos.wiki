# Sistema GRI - Gestor de Reclamos Internos

## 1. Descripción general del sistema

El sistema **GRI (Gestor de Reclamos Internos)** está diseñado para centralizar y administrar los reclamos de los usuarios dentro de una organización.  

El flujo de trabajo comienza cuando un **Usuario** genera un **Reclamo**, que es gestionado por un **Agente** de un área específica. El sistema permite seguir el estado del reclamo a través de un historial, y una vez que el reclamo es resuelto, el usuario lo califica para finalizar el proceso.

---

## 2. Entidades

**USUARIO:** Representa a la persona que genera el reclamo.  
- **Atributos:** ID_usuario, fecha_alta_usuario, nombre, apellido, e-mail, área, rol, contraseña.  
- **Clave primaria:** ID_usuario.  

**AGENTE:** Representa al miembro del equipo responsable de gestionar los reclamos.  
- **Atributos:** ID_agente (clave primaria), id_usuario.  
- **Nota:** Existe una relación de especialización donde un Agente es un tipo de Usuario, heredando sus atributos.

**RECLAMO:** Representa el reclamo o incidencia en sí mismo.  
- **Atributos:** ID_reclamo, descripción, ID_agente, ID_usuario, fecha_hora_inicio, fecha_hora_finalización, resolución, prioridad, calificación.  
- **Clave primaria:** ID_reclamo.

**HISTORIAL_ESTADO_RECLAMO:** Almacena los diferentes estados por los que pasa un reclamo.  
- **Atributos:** ID_historia_reclamo, estado, fecha_hora, ID_reclamo.  
- **Clave primaria:** ID_historia_reclamo.

---

## 3. Relaciones

- **Genera:** Conecta USUARIO con RECLAMO.  
  - Un Usuario puede generar uno o varios Reclamos.  
  - Un Reclamo es generado por un único Usuario.

- **Califica:** Conecta USUARIO con RECLAMO.  
  - Un Usuario puede calificar uno o varios Reclamos.  
  - Un Reclamo es calificado por un único Usuario (el que lo generó).

- **Atiende:** Conecta AGENTE con RECLAMO.  
  - Un Agente puede atender uno o varios Reclamos.  
  - Un Reclamo es atendido por un único Agente.

- **Inicia:** Conecta RECLAMO con HISTORIAL_ESTADO_RECLAMO.  
  - Un Reclamo puede tener múltiples entradas en el historial, reflejando su progresión a través de diferentes estados.  
  - Cada entrada en el historial corresponde a un único Reclamo.

---

## 4. Flujo de Procesos y Almacenamiento en Base de Datos

1. **Registro de Usuario:**  
   - Un usuario se registra ingresando sus datos: nombre, apellido, área, email y contraseña.  
   - Estos datos se almacenan en la tabla `usuario`.  
   - **Tabla involucrada:** `usuario`

2. **Asignación de rol de Agente:**  
   - Un administrador asigna el rol de agente a un usuario existente.  
   - La información se refleja en los campos `rol` de `usuario` y se crea un registro en la tabla `agente`.  
   - **Tablas involucradas:** `usuario`, `agente`

3. **Generación de Reclamo:**  
   - Un Usuario crea un reclamo, ingresando descripción y prioridad.  
   - El reclamo se guarda en la tabla `reclamo` con referencia al usuario que lo generó.  
   - Inicialmente, el campo `id_agente` puede estar vacío hasta la asignación.  
   - **Tabla involucrada:** `reclamo`

4. **Asignación de Reclamo a Agente:**  
   - Un Agente disponible se asigna el reclamo.  
   - Se actualiza el campo `id_agente` en `reclamo` para reflejar la responsabilidad.  
   - **Tabla involucrada:** `reclamo`

5. **Gestión y cierre del reclamo:**  
   - El Agente atiende el reclamo y actualiza su estado durante el proceso.  
   - Cada cambio de estado se registra en la tabla `historial_estado_reclamo` con la fecha y hora correspondiente.  
   - Cuando se resuelve, se actualiza el campo `resolucion` en `reclamo`.  
   - **Tablas involucradas:** `reclamo`, `historial_estado_reclamo`

6. **Calificación del Reclamo:**  
   - Una vez resuelto, el Usuario califica el reclamo.  
   - La calificación se almacena en el campo `calificacion` de la tabla `reclamo`, cerrando formalmente el proceso.  
   - **Tabla involucrada:** `reclamo`

---

## Diagrama de Entidad Relación
![DER-SistReclamos](https://github.com/user-attachments/assets/19d5dcad-c8d0-40bf-a130-b428e120a4ca)

## Modelo Relacional
![diagrama relacional](https://github.com/user-attachments/assets/3de24bfb-447c-4fad-be25-9982f3440011)

## Script de la Base de Datos

```sql
CREATE TABLE usuario (
  id_usuario BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  fecha_alt_usuario TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  nombre TEXT CHECK (char_length(nombre) <= 30),
  apellido TEXT CHECK (char_length(apellido) <= 30),
  email TEXT UNIQUE CHECK (char_length(email) BETWEEN 8 AND 100),
  area TEXT CHECK (char_length(area) <= 10),
  rol TEXT CHECK (char_length(rol) <= 10),
  "contraseña" TEXT CHECK (char_length("contraseña") BETWEEN 7 AND 20)
);

CREATE TABLE agente (
  id_agente_pk BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  id_usuario BIGINT REFERENCES usuario (id_usuario)
);

CREATE TABLE reclamo (
  id_reclamo BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  id_usuario BIGINT REFERENCES usuario (id_usuario),
  id_agente BIGINT REFERENCES agente (id_agente_pk),
  descripcion_reclamo TEXT CHECK (char_length(descripcion_reclamo) <= 300),
  prioridad TEXT CHECK (char_length(prioridad) <= 5),
  fecha_hora_inicio TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  calificacion INT CHECK (calificacion BETWEEN 0 AND 9),
  resolucion TEXT CHECK (char_length(resolucion) <= 300)
);

CREATE TABLE historial_estado_reclamo (
  id_historia_reclamo BIGINT PRIMARY KEY GENERATED ALWAYS AS IDENTITY,
  id_reclamo BIGINT REFERENCES reclamo (id_reclamo),
  estado TEXT CHECK (char_length(estado) <= 10),
  fecha_hora TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

