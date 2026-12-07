# TECinnovaacces
Sistema web de automatización para reporte, reactivación y reposición de tarjetas de acceso institucional (TecNM Campus Matehuala) - BitStream Innova.

# AccesoTec — Sistema Web de Control de Acceso y Reposición de Tarjetas

**Empresa Consultora:** BitStream Innova  
**Cliente:** Instituto Tecnológico Nacional de México, Campus Matehuala  
**Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007)

---
## 6. Manual de Uso y Pruebas

### 6.1 Uso por rol en el sistema
* **Portal del Alumno:**
  * Inicia sesión con matrícula (`24669001` o `24669002`) y contraseña `Tec2026*`.
  * Registra la incidencia de tu tarjeta institucional (daño físico, fallo de lectura o extravío) y revisa su estatus en el panel.
  * Genera y muestra tu **Pase QR Temporal** (vigente por 72 horas) al ingresar mientras se resuelve el trámite.
* **Portal del Guardia:**
  * Inicia sesión con identificador `SEG-01` y contraseña `Tec2026*`.
  * Valida el pase QR temporal del alumno en el punto de acceso.
  * Verifica que el escaneo quede asentado automáticamente en la bitácora digital (`bitacora_accesos_qr`).
* **Portal de Almacén:**
  * Inicia sesión con identificador `ALM-01` y contraseña `Tec2026*`.
  * Consulta las incidencias registradas y cambia el estatus (`Pendiente`, `En_Proceso`, `Resuelto`).
  * Reactiva el chip o asigna un nuevo código RFID al resolver el reporte, desactivando el pase temporal cuando corresponda.

### 6.2 Probar en red local y dispositivos móviles
1. En `backend/app.py`, configura `app.run(host="0.0.0.0", debug=True, port=5000)` para aceptar conexiones en la red local.
2. Ejecuta `ipconfig` en terminal para consultar la **Dirección IPv4** del adaptador activo (por ejemplo, `192.168.1.77`).
3. Si el Firewall de Windows bloquea la conexión entrante, habilita el puerto `5000` en PowerShell como administrador:
   ```powershell
   netsh advfirewall firewall add rule name="Flask AccesoTec 5000" dir=in action=allow protocol=TCP localport=5000
   
## 1. Descripción del Problema y Solución Propuesta

En el acceso del plantel y en la ventanilla del **Departamento de Almacén**, el trámite para reportar, reactivar o reponer tarjetas de acceso institucional dañadas o con fallas de lectura se realiza de forma manual. Se identificó que el área carece de procedimientos formales y registros físicos estandarizados, lo que provoca tiempos de espera, dependencia de los guardias de seguridad para ingresos provisionales y falta de trazabilidad.

**AccesoTec** digitaliza este proceso mediante una aplicación web desarrollada con **Python (Flask)**, **Microsoft SQL Server (`pyodbc`)** y **HTML/Bootstrap**, incorporando:
- **Portal del Alumno:** Registro de incidencias en línea, consulta de estatus y generación automática de un **Pase QR Temporal** válido por 72 horas.
- **Portal del Guardia:** Validación rápida de pases QR temporales en torniquetes y registro automático en bitácora digital.
- **Portal de Almacén:** Control centralizado de reportes, actualización de estados (`Pendiente`, `En_Proceso`, `Resuelto`), reactivación o asignación de nuevo código RFID y desactivación automática del pase temporal al resolver.

---

## 2. Diagrama del Proceso Automatizado (TO-BE)

```mermaid
flowchart TD
    A[Alumno detecta fallo en tarjeta] --> B[Inicia sesión en AccesoTec]
    B --> C[Registra incidencia en línea]
    C --> D[(SQL Server: incidencias_acceso)]
    D --> E[Genera Pase QR Temporal - 72h]
    E --> F[Guardia valida QR en acceso]
    F --> G[(Registra en bitacora_accesos_qr)]
    C --> H[Almacén atiende reporte en panel]
    H --> I{¿Requiere nuevo plástico?}
    I -->|Sí| J[Asigna nuevo RFID y marca Resuelto]
    I -->|No| K[Reactiva chip y marca Resuelto]
    J --> L[QR temporal queda inactivo y tarjeta Activa]
    K --> L
