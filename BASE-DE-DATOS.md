## Diagrama de Entidad Relación 
![DER-SistReclamos](https://github.com/user-attachments/assets/4c969a4d-e2bc-42ac-a9b3-5bb89247e443)

## Diagrama Relacional
![diagrama relacional](https://github.com/user-attachments/assets/3de24bfb-447c-4fad-be25-9982f3440011)

## Script de la BBDD

**create table** usuario (  
  id_usuario bigint primary key generated always as identity,  
![diagrama relacional](https://github.com/user-attachments/assets/3de24bfb-447c-4fad-be25-9982f3440011)

  fecha_alt_usuario timestamptz not null default now(),  
  nombre text check (char_length(nombre) <= 30),  
  apellido text check (char_length(apellido) <= 30),  
  email text unique check (char_length(email) between 8 and 100),  
  area text check (char_length(area) <= 10),  
  rol text check (char_length(rol) <= 10),  
  "contraseña" text check (char_length("contraseña") between 7 and 20)  
);


**create table** agente (  
  id_agente_pk bigint primary key generated always as identity,  
  id_usuario bigint references usuario (id_usuario)  
);


**create table** reclamo (  
  id_reclamo bigint primary key generated always as identity,  
  id_usuario bigint references usuario (id_usuario),  
  id_agente bigint references agente (id_agente_pk),  
  descripcion_reclamo text check (char_length(descripcion_reclamo) <= 300),  
  prioridad text check (char_length(prioridad) <= 5),  
  fecha_hora_inicio timestamptz not null default now(),  
  calificacion int check (calificacion between 0 and 9),  
  resolucion text check (char_length(resolucion) <= 300)  
);


**create table** historial_estado_reclamo (  
  id_historia_reclamo bigint primary key generated always as identity,  
  id_reclamo bigint references reclamo (id_reclamo),  
  estado text check (char_length(estado) <= 10),  
  fecha_hora timestamptz not null default now()  
);


