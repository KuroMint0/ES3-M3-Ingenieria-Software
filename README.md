# Módulo 3 · Adopciones — Sistema municipal de tenencia responsable de mascotas

Ingeniería de Software (TI3043) · INACAP Antofagasta · Sección FB50-C1 · Grupo G03

Módulo de Adopciones: publicar animales disponibles, registrar postulaciones de
vecinos, evaluarlas (aprobar/rechazar), concretar la adopción (actualizando el tutor
en el Módulo 1) y hacer el seguimiento posterior.

**Video**
> https://youtu.be/CNEC3Dc3Myk

**Commit mostrado en el video**
> `2945e56c2bbdcd51d89cdae60ecb58a458c80be7`

**Presentación**
> https://docs.google.com/presentation/d/1hSqpEJPc1LAWP-Zf6gS4g71uDDYoh33x/edit?usp=drive_link&ouid=101004661353703582285&rtpof=true&sd=true

## Stack

- **Python 3.11+** · **Django 5 + Django REST Framework** (API REST)
- **MongoDB** (vía `pymongo`) — base propia del módulo: `tr_adopciones`
- Integración con el **núcleo del docente** y el **M1 simulado** por API REST + JSON

> No se usa el ORM de Django (es para bases SQL). El dominio vive en MongoDB.

## Cómo ejecutarlo

**Prototipo desplegado (Render):** https://adopciones-tr-onrender-com.onrender.com
(comprobación rápida: `/api/adopciones/salud` responde `{"estado":"ok","modulo":3,"nombre":"adopciones"}`).

> Render usa el plan gratuito: el servicio y el núcleo del docente **se duermen**.
> La primera petición puede tardar entre 30 y 60 segundos; reintenta antes de dar por caído el servicio.

### Requisitos

- **Python 3.11 o superior** (recomendado 3.12 o 3.13) y **Git**.
- Una base **MongoDB**: la cadena `MONGO_URI` de Atlas (o `mongodb://localhost:27017` si tienes Mongo local).
- Este proyecto es **Python/Django: no usa npm** (no hay `package.json`; no se ejecuta `npm install`).

### Pasos en local

**Windows (PowerShell)**

```powershell
git clone https://github.com/KuroMint0/ES3-M3-Ingenieria-Software
cd ES3-M3-Ingenieria-Software
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

**Linux / macOS**

```bash
git clone https://github.com/KuroMint0/ES3-M3-Ingenieria-Software
cd ES3-M3-Ingenieria-Software
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Luego, en ambos casos:

1. Edita `.env` y define `MONGO_URI` (y `MONGO_DB=tr_adopciones`). El `.env` **no se sube al repositorio**.
2. *(Opcional, primera vez)* `python manage.py sembrar_demo` crea los índices y los datos de prueba.
   Escribe en la base indicada en `MONGO_URI`: si es una base compartida, avisa al equipo antes.
3. Levanta el servidor: `python manage.py runserver`
4. Abre http://localhost:8000 e inicia sesión con un usuario de prueba (ver más abajo).

## Variables de entorno

| Variable | Para qué |
|---|---|
| `DJANGO_SECRET_KEY` | Clave de Django (no subir la real) |
| `DJANGO_DEBUG` | `True` en local, `False` en producción |
| `DJANGO_ALLOWED_HOSTS` | Hosts permitidos (coma-separados) |
| `NUCLEO_URL` | URL del núcleo del docente (M1 simulado incluido) |
| `MONGO_URI` | Cadena de conexión a MongoDB |
| `MONGO_DB` | Nombre de la base (`tr_adopciones`) |

## Usuarios de prueba (núcleo) — clave común `tenencia2026`

| RUT | Perfil | Para probar |
|---|---|---|
| 17777777-3 | funcionario | Publicar, evaluar, seguimiento |
| 11111111-1 | vecino | Postular |
| 9876543-3 | vecino | Vecino con **prohibición de tenencia** (RN-04) |

## Historias de usuario

| ID | Historia | Responsable (GitHub) | Estado |
|---|---|---|---|
| HU-01 | Como vecino tutor quiero postular a un animal en adopción, para iniciar mi proceso de adopción. | SebastianOrtegaV | funciona |
| HU-02 | Como vecino tutor quiero conocer el estado de mis postulaciones, para saber en qué etapa están. | crimaxi | funciona |
| HU-03 | Como vecino tutor quiero mantener hasta dos postulaciones activas, para aumentar mis posibilidades de adoptar si una es rechazada. | crimaxi | funciona |
| HU-04 | Como funcionario quiero publicar nuevos animales para adopción, para que los vecinos puedan verlos y postular. | crimaxi | funciona |
| HU-05 | Como vecino tutor quiero postular aunque el animal ya tenga postulantes, para no perder la oportunidad si los demás son rechazados. | nnnnagato | funciona |
| HU-06 | Como vecino tutor quiero que se me avise cuando una postulación sea cancelada, para estar al tanto de mis postulaciones. | nnnnagato | funciona |
| HU-07 | Como vecino tutor quiero completar un formulario con datos de vivienda y consentimiento familiar, para formalizar mi solicitud cumpliendo la ley. | SebastianOrtegaV | funciona |
| HU-08 | Como funcionario quiero subir archivos de seguimiento post-adopción, para registrar el estado del animal. | SebastianOrtegaV | funciona |
| HU-09 | Como funcionario quiero evaluar las postulaciones, para aprobarlas o rechazarlas según los antecedentes del postulante. | KuroMint0 | funciona |
| HU-10 | Como funcionario quiero registrar cuando un animal es devuelto, para que vuelva a estar disponible. | KuroMint0 | funciona |
| HU-11 | Como funcionario quiero que al aprobar una adopción se actualice el RUT del tutor en el M1, para mantener la información centralizada y al día. | nnnnagato | funciona (alcance acotado, ver nota) |
| HU-12 | Como funcionario quiero que el sistema bloquee postulaciones de personas con prohibición de tenencia o que superen el límite de animales, para asegurar el cumplimiento legal. | KuroMint0 | funciona (alcance acotado, ver nota) |
| HU-13 | Como funcionario quiero publicar solo animales con microchip, para asegurar su trazabilidad. | crimaxi | funciona |
| HU-14 | Como funcionario quiero cerrar una adopción solo con 2 controles de seguimiento válidos, para garantizar el bienestar del animal. | crimaxi | funciona |
| HU-15 | Como funcionario quiero exigir justificación si la devolución ocurre tras 30 días, para registrar los motivos. | KuroMint0 | funciona |
| HU-16 | Como funcionario quiero cerrar automáticamente la recepción de postulaciones al aprobar una adopción, para evitar que sigan postulando a un animal que ya tiene hogar. | SebastianOrtegaV | funciona |

**Nota HU-12 (cambio respecto del plan):** la historia original también bloqueaba a las personas menores de edad.
Se acotó porque el núcleo (`GET /api/nucleo/usuarios/{rut}`) y el M1 solo entregan RUT, nombre, perfil y
prohibición de tenencia: no exponen la edad ni la fecha de nacimiento, por lo que no es posible validarla.
Se mantienen los dos bloqueos que sí se pueden verificar: prohibición de tenencia (409 `PROHIBICION_TENENCIA`) y
más de 3 animales a cargo (409 `max_animales`).

**Nota HU-11 (alcance de lo verificable):** al aprobar una postulación el módulo envía el nuevo tutor al M1 con
`PATCH /api/registro/animales/{id}/tutor` y registra el resultado (HTTP 200, `ok`) en la colección `sincronizaciones`,
con hasta 3 reintentos si el M1 no responde. El M1 simulado del núcleo acepta la llamada, pero no conserva el cambio:
al consultar el animal después, `tutorRut` sigue con su valor original. Por eso el efecto no es visible en el M1 simulado,
aunque el módulo cumple su parte del contrato.

## Endpoints (contrato del módulo)

| Método y ruta | Perfil | Historia |
|---|---|---|
| `GET /api/adopciones/salud` | público | — |
| `GET /api/adopciones/disponibles` | público | animales publicados y disponibles |
| `GET /api/adopciones/mis-avisos` | público (pantalla; inicia sesión en el núcleo) | HU-06: bandeja de avisos |
| `POST /api/adopciones/publicaciones` | funcionario | HU-04 y HU-13: publicar animal con microchip |
| `GET /api/adopciones/postulaciones` | vecino (las suyas) o funcionario (todas; `?animalId=&estado=`) | HU-02 y HU-09: listar postulaciones |
| `POST /api/adopciones/postulaciones` | vecino | HU-01, HU-03, HU-05, HU-07 y HU-12: postular con formulario |
| `GET /api/adopciones/postulaciones/{id}` | funcionario o vecino dueño | HU-09: detalle de la postulación |
| `PATCH /api/adopciones/postulaciones/{id}/estado` | funcionario | HU-09, HU-10, HU-11, HU-14, HU-15 y HU-16: evaluar, aprobar (envía el tutor al M1), devolver y cerrar |
| `POST /api/adopciones/postulaciones/{id}/cancelar` | vecino dueño | HU-06: cancelar y recibir aviso |
| `GET /api/adopciones/notificaciones` | autenticado | HU-06: listar avisos |
| `PATCH /api/adopciones/notificaciones/{id}/leida` | autenticado | HU-06: marcar aviso como leído |
| `POST /api/adopciones/sincronizaciones` | autenticado | HU-11: sincronizar el tutor con el M1 (uso manual) |
| `GET /api/adopciones/postulaciones/{id}/seguimientos` | funcionario, jefatura | HU-08: listar controles |
| `POST /api/adopciones/postulaciones/{id}/seguimientos` | funcionario | HU-08: registrar control |
| `GET /api/adopciones/postulaciones/{id}/seguimientos/{controlId}/archivo` | funcionario, jefatura | HU-08: descargar evidencia |

La postulación se envía en JSON con `animalId` y el objeto `formulario`.
`tipoVivienda`, `patioExterior`, `otrosAnimales`, `presenciaNinos` y
`consentimientoFamiliar` son obligatorios; el consentimiento debe ser `true`.
Las postulaciones activas duplicadas del mismo vecino al mismo animal se rechazan.
Al aprobar una postulación, el animal pasa a `adoptado` y las demás postulaciones
pendientes para ese animal quedan `cancelada_por_adopcion_concretada`.

Los controles HU-08 se guardan en GridFS de MongoDB (no en el disco local) y
aceptan PDF, JPG y PNG de hasta 5 MB; se valida tanto la extensión como la firma
del contenido. Se pueden registrar controles cuando la postulación está en estado
`adopcion_concretada`. Los nuevos controles quedan marcados `control_valido: true`;
el proceso solo se puede cerrar desde `adopcion_concretada` cuando ya tiene dos
controles válidos. El cierre actualiza el estado a `adopcion_cerrada`.

Para dejar los datos de demostración listos para las verificaciones:

```bash
python manage.py sembrar_demo
```

Convenciones: rutas en plural, respuestas JSON, errores `{"error":{"codigo","mensaje"}}`,
listados `?page=1&limit=20`, fechas ISO 8601 UTC, `404` para lo que no existe,
`401` sin token, `403` perfil sin permiso.

## Despliegue (Render)

- **Build command:** `pip install -r requirements.txt`
- **Start command:** `gunicorn config.wsgi:application`
- Define `DJANGO_DEBUG=False` y `NUCLEO_URL=https://nucleo-tr.onrender.com`.
- Configura `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS`, `MONGO_URI` y `MONGO_DB`
  desde las variables de entorno del servicio en Render. No agregues secretos al
  repositorio ni al archivo `render.yaml`.
- Al crear el servicio desde `render.yaml`, su nombre será `adopciones-tr`; confirma
  la URL asignada por Render antes de actualizar `entrega.json`.
