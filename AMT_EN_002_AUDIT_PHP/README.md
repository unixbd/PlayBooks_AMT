# AMT_EN_002_AUDIT_PHP

## Tablero de Validación y Consulta de Aplicabilidad de CVE PHP

Este proyecto automatiza la **validación y consulta** de aplicabilidad de boletines de seguridad de **PHP** sobre la infraestructura de servidores de **AMT (Linux y Windows)**, generando una matriz por instancia de PHP (`Host CLI`, `PHP-FPM`, `FPM Pools`, `Apache mod_php`, `Plesk`, `LSAPI`, `Contenedores` e `IIS/Windows`) y un archivo CSV adjunto para análisis.

> **Alcance:** Este tablero es exclusivamente de **validación y consulta** (no aplica cambios ni incluye instrucciones de mitigación; únicamente reporta la evidencia recolectada y el estado de aplicabilidad por CVE).

---

### 1. Boletines y Reglas por CVE

El catálogo de boletines se define en [`vars/boletines_php.yml`](vars/boletines_php.yml). Para cualquier instancia con versión **parcheada** (igual o superior al mínimo de su rama en el boletín correspondiente), el estado es **`NO APLICA`**. Para versiones **EOL (`< 8.2.0`)**, incluidas las de Plesk, todas las celdas se marcan como **`APLICA`** para indicar que requieren migración.

| Boletín | CVE | Ramas | Regla de Aplicabilidad |
| :--- | :--- | :--- | :--- |
| **[CERT-EU 2026-018](https://cert.europa.eu/publications/security-advisories/2026-018/)** *(mín. 8.2.35 / 8.3.36 / 8.4.27 / 8.5.12)* | **CVE-2026-109618** | 8.2–8.5 | Solo versión → `APLICA` |
| | **CVE-2026-109619** | 8.2–8.5 | Solo versión → `APLICA` |
| **[Boletín PHP 19-Nov-2026](https://www.php.net/archive/2026.php)** *(mín. 8.2.36 / 8.3.37 / 8.4.28 / 8.5.13)* | **CVE-2026-129474** | 8.2–8.5 | `fatal_error_backtraces=1` y `zend.exception_ignore_args=0` → `APLICA`. Si `zend.exception_ignore_args=1` o `fatal_error_backtraces=0` → `NO APLICA (MITIGADO POR CONFIG)`. Si no se puede leer o es `NA` → `CONDICIONAL`. |
| | **CVE-2026-129182** | 8.2–8.5 | Solo versión → `APLICA` |
| | **CVE-2026-129496** | 8.2–8.5 | Solo versión → `APLICA` |
| | **CVE-2026-129289** | 8.2–8.5 | `PHP_FPM` / `FPM_POOL` con `fastcgi_keep_conn on` o `enablereuse=on` → `CONDICIONAL`; sin reutilización → `NO APLICA (MITIGADO POR CONFIG)`. `LSAPI` / `CONTAINER` → `CONDICIONAL`. Resto (incl. IIS) → `NO APLICA`. |
| | **CVE-2026-126714** | 8.2–8.5 | `session.save_handler=files` o `N/D` → `CONDICIONAL`. Otro handler → `NO APLICA (MITIGADO POR CONFIG)`. |
| | **CVE-2026-115560** | 8.2–8.5 | `session.upload_progress.enabled=1` o `N/D` → `CONDICIONAL`. Con `0` → `NO APLICA (MITIGADO POR CONFIG)`. |
| | **CVE-2026-129481** | 8.3–8.5 | Solo versión en ramas 8.3–8.5 → `APLICA`. En rama 8.2 → `NO APLICA`. |

---

### 2. Definición de Estados

| Estado en Matriz | Etiqueta en Correo | Significado |
| :--- | :--- | :--- |
| `APLICA` | `APLICA` (Rojo) | Versión vulnerable y condición de configuración confirmada (o rama EOL `< 8.2.0`). |
| `CONDICIONAL` | `COND.` (Ámbar) | Versión vulnerable, pero la condición depende de la aplicación (*gadget chain*, `php://input`) o no se pudo leer el parámetro (`N/D` / `NA`). |
| `MITIGADO` | `MITIG.` (Azul) | Versión vulnerable, pero la configuración leída demuestra que la condición no se cumple (`NO APLICA (MITIGADO POR CONFIG)`). |
| `NO_APLICA` | `N/A` (Verde) | Versión con parche aplicado, rama fuera del alcance del CVE o vector que no aplica al SAPI. |
| `ND` | `N/D` (Gris) | Versión no identificada (`Desconocida`), servidor sin PHP (`SIN_PHP`) o sin conectividad (`SIN_CONEXION`). |

---

### 3. Orígenes de Instancia y Método de Lectura

* **`HOST_CLI` / `PLESK` / `WIN_CLI` / `WIN_PLESK` / `WIN_IIS`:** Ejecución directa de `php -r 'ini_get(...)'` sobre cada binario detectado (en Windows mediante archivo `.php` temporal y lectura de handlers FastCGI en `applicationHost.config` de IIS).
* **`PHP_FPM` y `FPM_POOL`:** Ejecución de `php-fpm -i` para obtener los valores efectivos base de FPM (con su propio `php.ini` y `conf.d`), seguida de la lectura de los archivos de pool (`pool.d/*.conf` y `php-fpm.d/*.conf`) donde las directivas `php_admin_value`, `php_admin_flag`, `php_value` y `php_flag` sobrescriben la configuración base y generan una fila por pool.
* **`APACHE_MODPHP`:** Lectura del `php.ini` y `conf.d` del SAPI `apache2` (Debian/Ubuntu) o `/etc/php.ini` + `/etc/php.d` (RHEL/CentOS cuando existe `libphp*.so`), tomando la última línea no comentada.
* **`LSAPI`:** Detección de binarios `lsphp` y lectura mediante binario `php` hermano cuando está disponible.
* **`CONTAINER`:** Inspección de contenedores activos Docker y Podman (`timeout 5`). En Linux lee versión y directivas vía `php -r`; en Windows lee únicamente versión.

#### Limitaciones Conocidas
* **Ejecución sin `sudo` (`become`):** Si el usuario de conexión no tiene permisos de lectura sobre un `php.ini` de Apache o un archivo de pool `.conf`, las directivas se marcan como `N/D` y las celdas dependientes pasan a `CONDICIONAL`.
* **Contenedores Windows:** Solo se extrae la versión de PHP; las directivas `php.ini` quedan en `N/D`.
* **Pools de PHP-FPM:** La ruta de `pool.d` / `php-fpm.d` se infiere a partir del directorio de `Loaded Configuration File` reportado por `php-fpm -i`.

---

### 4. Cómo Añadir un Nuevo Boletín

Para incorporar un nuevo boletín de seguridad sin modificar la lógica del playbook ni las plantillas:
1. Edita [`vars/boletines_php.yml`](vars/boletines_php.yml).
2. Agrega una entrada bajo `boletines_php` con `id`, `nombre`, `url`, `min_versions` por rama y la lista `cves` indicando `id`, `ramas`, `regla` (`solo_version`, `ini_condicion`, `fpm_reuse`, `session_files`, `upload_progress`), `riesgo` y `titulo`.

---

### 5. Salida: Notificación por Correo y Adjuntos (HTML Interactivo + CSV)

* **Cuerpo del Correo (`email_template.j2`):** Notificación ejecutiva ligera con el encabezado/pie institucional y los 6 KPIs globales, indicando que los reportes completos se encuentran adjuntos (sin incluir la matriz HTML en el cuerpo).
* **Tablero Interactivo Adjunto (`reporte_interactivo.html.j2`):** Archivo HTML autónomo (sin dependencias externas) para abrir en navegador, con KPIs clicables, resumen por boletín/CVE, filtros dinámicos (búsqueda, boletín, estado, origen, solo EOL), ordenamiento por columnas y exportación de vistas filtradas a CSV.
* **CSV Adjunto (`matriz_csv.j2`):** Archivo UTF-8 con BOM (`;` como delimitador, compatible con Excel) que contiene una fila por instancia con todas las columnas de servidor, configuración leída, estado textual completo por cada CVE, resumen y motivo.

---

### 6. Historial

* **v3 (Tablero de Aplicabilidad):** Conversión a tablero de validación y consulta por instancia; catálogo extensible en `vars/boletines_php.yml`; lectura de configuración efectiva en `PHP-FPM`, pools, `Apache mod_php`, `Plesk`, `LSAPI`, `IIS` y contenedores; generación de matriz HTML y CSV adjunto.
* **v2 (Boletín PHP 19-Nov-2026):** Incorporación de los 7 CVEs de noviembre 2026 y umbrales `8.2.36 / 8.3.37 / 8.4.28 / 8.5.13`.
* **v1 (CERT-EU 2026-018):** Auditoría inicial para `CVE-2026-109618` y `CVE-2026-109619`.
