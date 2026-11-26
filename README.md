# 🏋️ GymFit Center A.D. — Plataforma de Gestión de Gimnasio

Proyecto integrador desarrollado para el ciclo formativo de **2º de Desarrollo de Aplicaciones Multiplataforma (DAM)**.

---

## 📋 ¿De qué trata el proyecto?

Es una aplicación pensada para facilitar la gestión diaria de **GymFit Center A.D.**, ayudando tanto a los clientes del gimnasio como al personal que lo administra. Todas las partes del programa están conectadas entre sí a través de un servidor central (API REST) que guarda y actualiza la información en una base de datos:

- **[App Móvil Android (`./android/`):](./android/)** Es la aplicación que usan los clientes en su móvil. Desde ella pueden ver los horarios de las clases (CrossFit, entrenamiento funcional, clases dirigidas, etc.), apuntarse o cancelar su plaza descontando sesiones de su bono, revisar sus pagos (Bizum, efectivo o tarjeta), generar un código QR para entrar al gimnasio, comprar productos en la tienda y ganar medallas o puntos por entrenar (*GymFit Badges & Quests*).
- **[Web de Administración (`./webAdmin/`):](./webAdmin/)** Es una página web privada para los trabajadores y administradores del gimnasio. Sirve para dar de alta o gestionar usuarios y bonos, organizar los horarios de las clases y controlar cuánta gente cabe en cada sala, revisar pagos y gestionar el catálogo y el inventario de la tienda.
- **[Web de Clases (`./webClases/`):](./webClases/)** Es una pantalla pensada para ponerse en las televisiones o monitores de las salas de entrenamiento. Muestra en tiempo real qué alumnos han confirmado su asistencia con el QR y cuál es la clase que toca a continuación.
- **[Servidor / API REST (`./api/`):](./api/)** Es el cerebro que hace funcionar todo por detrás. Se encarga de comprobar los inicios de sesión, restar las sesiones del bono cuando alguien reserva una clase, validar los códigos QR de entrada y guardar todos los datos de forma segura.

---

## 🏗️ ¿Cómo funciona por dentro? (Arquitectura)

El sistema funciona conectando las diferentes pantallas (móvil y páginas web) a un mismo servidor central. Cuando un usuario hace cualquier acción, la aplicación le pide o envía los datos al servidor, y este los guarda en la base de datos.

```text
+-------------------------------------------------------------------+
|               APLICACIONES QUE USAN LAS PERSONAS                  |
|  [App Android]        [Web de Administración]     [Web de Clases] |
+--------+-----------------------+-------------------------+--------+
         |                       |                         |
         +-----------------------+-------------------------+
                                 |
                                 v
                  +------------------------------+
                  |  SERVIDOR CENTRAL (API REST) |
                  |         Spring Boot          |
                  +--------------+---------------+
                                 |
                                 v
                  +------------------------------+
                  |        BASE DE DATOS         |
                  |   Guarda toda la información |
                  +------------------------------+
```

---

## 🛠️ Herramientas y Tecnologías Utilizadas

- **Para la aplicación móvil:** Kotlin, Jetpack Compose y diseño de pantallas XML, incluyendo generación y lectura de códigos QR.
- **Para las páginas web:** React, creando pantallas divididas en bloques reutilizables para la administración y las salas.
- **Para el servidor y los datos:** Java con Spring Boot y una base de datos relacional organizada en tablas (`USUARIO`, `BONO`, `PAGO`, `CLASE`, `HORARIO`, `RESERVA`, `ACCESO_QR`, `PRODUCTO`, `COMPRA`, `DETALLE_COMPRA`).
- **Para el diseño y organización del trabajo:** Figma (para dibujar las pantallas antes de programarlas, usando colores oscuros con detalles en verde lima y azul eléctrico), Trello (para repartir y organizar las tareas del equipo), IntelliJ IDEA Ultimate, herramientas de apoyo con IA y Git / GitHub para guardar las versiones del código.

---

## 👥 Autores

- **David Moral Liébana** 2ºDAM - IES Virgen del Carmen
- **Alejandro González Real** 2ºDAM - IES Virgen del Carmen
