<p align="center">
  <img src="landing/favicon-192.png" width="96" alt="Pipo, el búho con lupa">
</p>

<h1 align="center">Pipo</h1>

<p align="center">
  <strong>Revisa la web de una pyme sin tocar su servidor y la explica en lenguaje llano.</strong><br>
  Seguridad, RGPD, SEO y velocidad, con un semáforo verde · ámbar · rojo.
</p>

<p align="center">
  <a href="https://www.pipoweb.com"><strong>www.pipoweb.com</strong></a>
</p>

<p align="center">
  <img src="docs/capturas/portada.png" alt="Portada de pipoweb.com" width="900">
</p>

---

## Qué hace

Escribes un dominio y en unos segundos Pipo te dice qué está bien, qué conviene revisar y
qué es urgente, sin tecnicismos. Está pensado para el dueño de un negocio que no sabe
—ni tiene por qué saber— qué es una cabecera HTTP o un registro DMARC.

<p align="center">
  <img src="docs/capturas/escaneo.png" alt="Resultado de un escaneo: semáforo por comprobación" width="900"><br>
  <sub>La propia web de Pipo pasando su escáner: 100/100, todo en verde.</sub>
</p>

## 100 % pasivo, a propósito

Pipo **solo mira lo que cualquier visitante o Google ya pueden ver**: la página pública, el
certificado, las cabeceras que manda el servidor y los registros DNS. No prueba contraseñas,
no fuerza nada, no busca vulnerabilidades. Es una decisión de diseño que gobierna todo el
código, no una frase de marketing:

- Las peticiones se identifican con su nombre (`PipoBot/1.0`); Pipo no se disfraza de navegador.
- La única comprobación que va un paso más allá (buscar archivos sensibles olvidados en el
  servidor) está **apagada por defecto** y solo se activa con consentimiento explícito.
- Para escanear hay que declarar ser el titular del dominio o tener permiso, y queda registrado.

## Qué revisa

| Área | Comprobaciones |
|---|---|
| **Seguridad** | Certificado SSL y redirección a HTTPS · cabeceras de seguridad · contenido cargado sin cifrar e integridad de scripts externos · CMS desactualizado · exposición del acceso privado · seguridad de la tienda online |
| **Correo y dominio** | SPF, DKIM y DMARC (suplantación de email) · CAA y DNSSEC · caducidad del dominio |
| **Cumplimiento** | Aviso legal, política de privacidad y cookies · trackers · accesibilidad básica (Ley 11/2023) |
| **Clientes** | SEO técnico · versión móvil, teléfono pulsable, formularios · velocidad (PageSpeed, móvil y ordenador) |

## Cómo funciona por dentro

```
dominio ──► validación (solo dominios públicos, nada de IPs internas)
        ──► ~15 comprobaciones en paralelo (asyncio)
        ──► nota 0-100 con una FÓRMULA FIJA y ponderada
        ──► la IA redacta la explicación en lenguaje llano
        ──► informe web + PDF con la marca de Pipo
```

**La nota nunca la pone la IA.** Se calcula con una fórmula determinista y reproducible
(`backend/app/puntuacion.py`); la IA solo escribe el texto, y su salida se valida por código
antes de guardarse, para que no pueda inventarse hallazgos ni cambiar prioridades.

**Cuando no se puede comprobar algo, se dice; no se cuenta como fallo.** Una web que no
responde, un DNS que no contesta o una página dibujada con JavaScript salen como
“no hemos podido comprobarlo”, nunca como una acusación. Buena parte de los tests existen
precisamente para que Pipo no acuse de más.

## Tecnología

| | |
|---|---|
| **Backend** | Python · FastAPI · httpx · dnspython · BeautifulSoup · SQLite |
| **IA** | Claude (Anthropic), tras una capa que desacopla el proveedor |
| **PDF** | WeasyPrint (HTML + CSS → PDF) |
| **Frontend** | HTML, CSS y JavaScript sin frameworks · fuentes autoalojadas · ilustraciones SVG |
| **Infraestructura** | Railway (API) · Vercel (web) · Resend (email) |
| **Tests** | pytest, sin red: a los checks se les pasa el HTML ya descargado |

<p align="center">
  <img src="docs/capturas/movil.png" alt="Pipo en el móvil" width="300">
</p>

## Estructura

```
landing/            web pública (portada, informe, páginas legales)
backend/
  app/
    main.py         endpoints de la API
    scanner.py      orquesta todas las comprobaciones en paralelo
    puntuacion.py   nota y semáforo, por fórmula fija
    checks/         una comprobación por archivo
    ia/             redacción del informe en lenguaje llano
    pdf/            informe descargable
  tests/
presentacion/       presentación del proyecto
video/              la presentación en vídeo (Remotion)
```

## Arrancarlo en local

```bash
# Web (habla con la API de producción, no hace falta nada más)
cd landing && python3 -m http.server 5500

# API, solo si vas a tocar el backend
cd backend
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/uvicorn app.main:app --reload --port 8000

# Tests
.venv/bin/python -m pytest
```

Las claves (Anthropic, PageSpeed, Resend) van en `backend/.env`, que no se sube al repositorio.

---

<p align="center">
  Hecho en Málaga por Alberto Yules · <a href="mailto:hola@pipoweb.com">hola@pipoweb.com</a>
</p>
