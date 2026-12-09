# Despliegue del Entorno ERP-CRM (Odoo 18 + PostgreSQL)

## 1. Visión general y prerrequisitos
He desplegado **Odoo Community 18.0** con **PostgreSQL 16** y **pgAdmin 4** con una arquitectura cliente/servidor en local.

* **Sistema y motor:** Windows 11 con Docker Desktop (`29.7.2`) y Docker Compose (`v5.3.1`).
* **Puertos libres necesarios:** `8069` (web Odoo), `8072` (gevent), `5432` (PostgreSQL) y `5050` (pgAdmin).

![Versiones de Docker y Docker Compose](SGE/img/Captura%20de%20pantalla%202026-12-09%20141843.png)

---

## 2. Arquitectura, estructura y configuración
El stack levanta los contenedores conectados en una red interna aislada y usa volúmenes persistentes (`sge_odoo_web_data`, `sge_odoo_db_data`, `sge_pgadmin_data`) para no perder datos al reiniciar.

![Estructura de directorios del proyecto](SGE/img/Captura%20de%20pantalla%202026-12-09%20142043.png)

* **Variables de entorno (`.env`):** Puse los puertos y credenciales locales de PostgreSQL (`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`) y pgAdmin (`PGADMIN_EMAIL`, `PGADMIN_PASSWORD`) copiando la plantilla `.env.example`.


* **Servidor Odoo (`ud02-despliegue/config/odoo.conf`):** Configuré `addons_path` para cargar módulos propios, `data_dir` para el *filestore*, `admin_passwd` como clave maestra y `list_db = True` para gestionar bases de datos en local.

  ![Archivo de configuración odoo.conf](SGE/img/Captura%20de%20pantalla%202026-12-09%20142335.png)

---

## 3. Proceso de despliegue

1. **Clonación y preparación:** Al clonar el repositorio, accedí al directorio del proyecto `SGE` y creé el archivo `.env` a partir de `.env.example` para definir las credenciales locales sin comprometer la seguridad en Git.

2. **Levantamiento de servicios:** Ejecuté `docker compose up -d` para descargar las imágenes y arrancar los contenedores de Odoo, PostgreSQL y pgAdmin en segundo plano.

   ![Ejecución de docker compose up -d](SGE/img/Captura%20de%20pantalla%202026-12-09%20135504.png)

   ![Comprobación de contenedores activos](SGE/img/Captura%20de%20pantalla%202026-12-09%20135614.png)

   ![Estado del stack en Docker Desktop](SGE/img/Captura%20de%20pantalla%202026-12-09%20135652.png)

3. **Creación de la base de datos e inicio de sesión:** Miré los puertos y vi que se generó el `8069`. A partir de ahí puse en el navegador la URL `http://localhost:8069`, creé la BD configurando el idioma en español de España y verifiqué el acceso al panel de aplicaciones.

   ![Formulario de creación de base de datos](SGE/img/Captura%20de%20pantalla%202026-12-09%20140554.png)

   ![Pantalla de inicio de sesión en Odoo](SGE/img/Captura%20de%20pantalla%202026-12-09%20140613.png)

   ![Panel principal de aplicaciones de Odoo](SGE/img/Captura%20de%20pantalla%202026-12-09%20140642.png)

4. **Activación de módulos base:** Desde el menú de aplicaciones activé los módulos principales del ERP-CRM: **Ventas**, **Compra**, **Inventario** y **Facturación / Contabilidad**.

   ![Módulo Ventas](SGE/img/Captura%20de%20pantalla%202026-12-09%20142431.png)

   ![Módulo Compra](SGE/img/Captura%20de%20pantalla%202026-12-09%20142624.png)

   ![Módulo Inventario](SGE/img/Captura%20de%20pantalla%202026-12-09%20142659.png)

   ![Módulo Facturación y Contabilidad](SGE/img/Captura%20de%20pantalla%202026-12-09%20142754.png)

---

## 4. Verificación y pruebas de humo
* **Logs y contenedores:** Comprobé con `docker compose logs --tail=20 odoo` que el servidor arranca  en el puerto `8069` sin errores de conexión con PostgreSQL.

  ![Logs de arranque del contenedor Odoo](SGE/img/Captura%20de%20pantalla%202026-12-09%20143021.png)

* **Prueba funcional en CRM:** Entré en el módulo de **CRM**, creé un nuevo flujo/oportunidad de prueba (`Ejemplo SL`) y verifiqué que se guarda correctamente en la base de datos.

  ![Creación de oportunidad de prueba en CRM](SGE/img/Captura%20de%20pantalla%202026-12-09%20143159.png)

  ![Ficha de oportunidad guardada en Odoo](SGE/img/Captura%20de%20pantalla%202026-12-09%20143228.png)

---

## 5. Seguridad y operación básica
* **Seguridad:** El archivo `.env` está excluido en `.gitignore` para no subir credenciales a GitHub y la `admin_passwd` se cifra al arrancar. En producción se desactivaría el gestor web (`list_db = False`) y se usaría un proxy inverso con HTTPS.
* **Operación y backups:** Para parar o reiniciar el entorno uso `docker compose stop`, `docker compose restart odoo` o `docker compose down`. Las copias de seguridad completas (base de datos SQL + *filestore*) se realizan desde `http://localhost:8069/web/database/manager` (opción **Backup**).

---

## 6. Errores resueltos

* **Gestión de `.env`:** Al inicio había dos archivos `.env` y Docker no cargaba las variables correctamente. Como **solución**, eliminé el archivo erróneo, copié `.env.example` y lo puse como `.env` (dejándolo fuera del repo con `.gitignore`) y recreé los contenedores.

* **Error `Database creation error: Access Denied`:** Al intentar crear la base de datos en Odoo, la contraseña maestra introducida no coincidía con la configurada en el entorno. Como **solución**, revisé y ajusté la clave maestra definida en `odoo.conf` (`admin_passwd`) y la introduje correctamente en el formulario web.
