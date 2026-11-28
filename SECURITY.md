# Security Documentation - Centro de Día Proyectar

Este documento resume las medidas de seguridad implementadas en el proyecto como referencia para auditorías futuras y demostración del nivel de hardening del sistema.

---

## Política de Reporte de Vulnerabilidades

Si descubres una vulnerabilidad de seguridad, por favor reportala **privadamente** a:

**seguridad@centroproyectar.com**

No la publiques en issues públicos ni foros. Nos comprometemos a evaluarla y responder en un plazo razonable.

---

## Medidas Implementadas

### 1. Autenticación y Autorización

| Medida | Implementación |
|--------|----------------|
| **Sesiones seguras** | `SESSION_COOKIE_HTTPONLY=True`, `SESSION_COOKIE_SECURE=True` (prod), `SESSION_COOKIE_SAMESITE='Lax'`, `SESSION_EXPIRE_AT_BROWSER_CLOSE=True`, `SESSION_COOKIE_AGE=3600` (1h), `SESSION_SAVE_EVERY_REQUEST=True` |
| **Hashing de contraseñas** | **Argon2** (`Argon2PasswordHasher`) como algoritmo principal, con **PBKDF2** como fallback. Configurado en `PASSWORD_HASHERS`. |
| **Rate limiting - Login** | **django-axes**: 5 intentos fallidos → bloqueo 1 hora (`AXES_FAILURE_LIMIT=5`, `AXES_COOLOFF_TIME=1`). Backend `AxesStandaloneBackend`. |
| **Rate limiting - API/Vistas** | **django-ratelimit**: `@ratelimit(key='ip', rate='10/m')` en endpoint de disponibilidad. DRF throttling: `AnonRateThrottle` 100/h, `UserRateThrottle` 1000/h. |
| **Logout seguro** | `CustomLogoutView` con `http_method_names = ['post']` (evita CSRF en logout por GET). |
| **JWT Rotation** | `ROTATE_REFRESH_TOKENS=True`, `BLACKLIST_AFTER_ROTATION=True` con `rest_framework_simplejwt.token_blacklist`. |
| **Password Reset Timeout** | `PASSWORD_RESET_TIMEOUT = 3600` (1 hora). |

---

### 2. Protección de Datos

| Medida | Implementación |
|--------|----------------|
| **Secretos fuera del código** | Cero secretos hardcodeados. `.env` en `.gitignore`. Lectura vía `os.environ.get()` / `os.environ[]`. `.env.example` versionado con placeholders. |
| **Base de datos con SSL** | Producción: `DATABASES['default']['OPTIONS'] = {'sslmode': 'require'}`. Conexión vía `DATABASE_URL` (Render/Supabase). |
| **Separación por ambiente** | `config/settings/development.py` (DEBUG=True, SQLite), `config/settings/production.py` (DEBUG=False, PostgreSQL + SSL), `config/settings/testing.py` (en memoria). `DJANGO_SETTINGS_MODULE` define el entorno. |

---

### 3. Seguridad Web (OWASP Top 10)

| Amenaza | Mitigación |
|---------|------------|
| **CSRF** | `CsrfViewMiddleware` activo. `{% csrf_token %}` en **todos** los formularios POST (63 formularios). `CSRF_COOKIE_HTTPONLY=True`, `CSRF_COOKIE_SECURE=True` (prod). |
| **XSS** | Autoescape de Django activado (default). **Sanitización con `bleach`** en campos de texto libre (`descripcion`, `observaciones`, `diagnostico`, `historia_clinica`, `planificacion_actividades`, `nombre` en Documento). |
| **SQL Injection** | Uso **exclusivo del ORM de Django** (`filter()`, `get()`, `Q objects`). Cero uso de `raw()`, `extra()`, `cursor.execute()`. Validado por grep en todo el código. |
| **Security Headers** | `SECURE_HSTS_SECONDS=31536000`, `SECURE_HSTS_INCLUDE_SUBDOMAINS=True`, `SECURE_HSTS_PRELOAD=True`, `SECURE_CONTENT_TYPE_NOSNIFF=True`, `X_FRAME_OPTIONS='DENY'`, `SECURE_REFERRER_POLICY='strict-origin-when-cross-origin'`, `SECURE_CROSS_ORIGIN_OPENER_POLICY='same-origin'`. |
| **CSP** | **django-csp 4.0** con `CONTENT_SECURITY_POLICY`: `default-src 'self'`, `script-src 'self' 'unsafe-inline' cdn.tailwindcss.com cdn.jsdelivr.net`, `style-src 'self' 'unsafe-inline' fonts.googleapis.com cdn.tailwindcss.com`, `font-src 'self' fonts.gstatic.com`, `img-src 'self' data:`, `connect-src 'self'`, `frame-ancestors 'none'`, `form-action 'self'`, `base-uri 'self'`. |
| **CORS** | `CORS_ALLOWED_ORIGINS` explícito (prod: `https://centro-proyectar.onrender.com`). `CORS_ALLOW_CREDENTIALS=True`. Sin `CORS_ALLOW_ALL_ORIGINS`. |

---

### 4. Gestión de Archivos

| Medida | Implementación |
|--------|----------------|
| **Límites de subida** | `FILE_UPLOAD_MAX_MEMORY_SIZE = 5 MB`, `DATA_UPLOAD_MAX_MEMORY_SIZE = 10 MB`. |
| **Validación en formularios** | `clean_foto()` en `PacienteForm` y `EmpleadoForm`: tamaño ≤ 5 MB, MIME real validado con **Pillow** (JPEG, PNG, GIF, WEBP). `DocumentoForm`: extensión (pdf, jpg, jpeg, png), tamaño ≤ 10 MB, sanitización de `nombre` y `descripcion`. |
| **Storage S3** | Supabase Storage (S3 compatible) en producción. `django-storages` con `S3Storage`, URLs firmadas (`querystring_auth=True`, `querystring_expire=3600`). Archivos privados, no listado de directorios. |

---

### 5. Integridad de Negocio

| Área | Implementación |
|------|----------------|
| **Cálculo de totales** | `FacturaVenta.calcular_total()` suma subtotales de detalles. Signals (`post_save`/`post_delete` en `DetalleVenta`, `Pago`) recalculan `subtotal`, `total` y `estado` atómicamente. |
| **Validación de montos** | Serializers validan `total == subtotal - descuento`. `descuento >= 0` (pendiente en modelo). `Pago.monto` validado > 0 (pendiente). |
| **Validaciones cruzadas** | Formularios: `fecha_fin > fecha_inicio`, `hora_fin > hora_inicio`, solapamiento de turnos, obra social → nro afiliado obligatorio, CUD → fecha vencimiento obligatoria. Serializers: misma lógica en API. |

---

### 6. Infraestructura y Despliegue

| Medida | Implementación |
|--------|----------------|
| **HTTPS forzado** | `SECURE_SSL_REDIRECT=True`, `SECURE_PROXY_SSL_HEADER=('HTTP_X_FORWARDED_PROTO', 'https')` (Render). HSTS 1 año con preload. |
| **DEBUG en producción** | `DEBUG=False` hardcodeado en `production.py`. `wsgi.py` usa `config.settings.production`. |
| **Dependencias auditadas** | `pip-audit` en CI: **0 vulnerabilidades conocidas** (DRF 3.18.3, Django 6.1.1, etc.). `uv lock` para reproducibilidad. |
| **Historial Git limpio** | `.gitignore` desde commit inicial (`.env`, `db.sqlite3`, `media/`, `staticfiles/`). Cero secretos en historial (`git log --all --full-history` limpio). `.env.example` versionado sin valores reales. |

---

## Herramientas de Auditoría Utilizadas

| Herramienta | Propósito |
|-------------|-----------|
| **pip-audit** | Escaneo de vulnerabilidades en dependencias (PyPI Advisory Database). Ejecutado en CI/CD. |
| **Auditoría manual (22 puntos)** | Revisión exhaustiva: login, secretos, BD, HTTPS, hashing, validación formularios, XSS/CSRF, SQLi, env vars, rate limiting, CORS, security headers, cookies, tokens, file uploads, pagos, DEBUG, dependencias, git history, claves comprometidas. |

---

## Resumen de Hardening

| Categoría | Estado |
|-----------|--------|
| Autenticación | ✅ Argon2, Axes, Ratelimit, JWT Rotation, Logout POST |
| Protección Datos | ✅ .env, SSL BD, Ambientes separados |
| OWASP Web | ✅ CSRF, XSS (bleach), SQLi (ORM), Headers, CSP, CORS |
| Archivos | ✅ Límites, Validación MIME, S3 firmado |
| Negocio | ✅ Cálculo servidor, Validaciones cruzadas |
| Infraestructura | ✅ HTTPS, DEBUG=False, pip-audit limpio, Git limpio |

---

*Documento generado tras auditoría de seguridad completa (22 puntos) y hardening implementado. Última actualización: 2026-11-28.*