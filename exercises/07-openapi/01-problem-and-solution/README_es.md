# Parte 1: El Problema y La Solución

## Resumen

En este ejercicio vas a vivir de primera mano la diferencia entre una API sin documentar y una documentada. Trabajarás con la MISMA API de dos formas distintas:

1. **Sin documentación** - Intenta averiguar cómo se usa
2. **Con Swagger/OpenAPI** - Comprueba lo fácil que resulta

---

## Actividad 1: La API Sin Documentar (10 minutos)

### Escenario

Un compañero ha construido una "Books API" pero no la ha documentado. Solo te ha enviado este mensaje:

> "¡Hola! He desplegado la Books API. Funciona, ¡averigua tú cómo!"

Tienes que integrarte con esta API, pero no tienes documentación.

### Preparación

```bash
cd exercises/07-openapi/01-problem-and-solution
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Linux/Mac
pip install -r requirements.txt
fastapi dev undocumented_api.py
```

La API está ahora en http://127.0.0.1:8000

### Tu Tarea

Usando solo Postman o curl, intenta responder a estas preguntas:

1. **¿Qué endpoints existen?**
   - Pista: prueba `/books`, `/api/books`, etc.

2. **¿Qué métodos HTTP admite cada endpoint?**

3. **En las peticiones POST:**
   - ¿Qué campos son obligatorios?
   - ¿Qué formato se espera?

4. **¿Cómo son las respuestas?**

5. **¿Hay parámetros de consulta (query parameters)?**
   - ¿Filtros? ¿Paginación? ¿Cómo se llaman los parámetros?

### Apunta Tu Experiencia

Mientras exploras, anota:
- ¿Cuánto tardas en averiguar cada cosa?
- ¿Cuántos errores te encuentras?
- ¿Qué seguridad tienes de haberlo encontrado todo?
- ¿Cuánta frustración sientes?

**Para la API (Ctrl+C) cuando termines de explorar.**

---

## Actividad 2: La API Documentada (10 minutos)

### ¡Ahora con Swagger UI!

Veamos la MISMA API, pero con documentación de verdad. Esta versión está escrita con FastAPI, que genera la especificación OpenAPI y Swagger UI a partir de las anotaciones de tipos y los modelos del código.

### Preparación

```bash
# Para antes la API anterior (Ctrl+C) y quédate en el mismo directorio
fastapi dev documented_api.py
```

### Explora Swagger UI

Abre el navegador y ve a: **http://127.0.0.1:8000/docs**

Verás Swagger UI: documentación interactiva de la API.

### Tu Tarea

Explora Swagger UI y responde a estas preguntas:

1. **Descubrir los endpoints** (1 minuto)
   - ¿Cuántos endpoints hay?
   - ¿Qué hace cada uno?
   - ¿Ha quedado más claro que antes?

2. **Pruebas interactivas** (5 minutos)

   Prueba estas operaciones con "Try it out":

   - **GET /api/books**
     - Ejecútalo
     - Prueba a filtrar: añade el parámetro `author=Orwell`
     - Prueba la paginación: añade `page=1&limit=2`

   - **POST /api/books**
     - Mira el esquema del cuerpo de la petición
     - Usa el ejemplo o crea tu propio libro
     - Ejecútalo y comprueba que se ha creado

   - **GET /api/books/{id}**
     - Prueba con el ID 1 (debería funcionar)
     - Prueba con el ID 999 (debería devolver 404)

   - **PUT /api/books/{id}**
     - Reemplaza un libro: envía el libro entero (title, author, year, isbn) con un título nuevo
     - Prueba a enviar solo `{"title": "New title"}` (debería devolver 422: PUT reemplaza, no modifica parcialmente)

   - **DELETE /api/books/{id}**
     - Borra un libro
     - Intenta hacer GET otra vez (debería dar 404)

3. **Entender los esquemas** (2 minutos)
   - Baja hasta la sección "Schemas"
   - Despliega el esquema "Book"
   - Mira todos los campos y sus tipos
   - Fíjate en qué campos son obligatorios y cuáles opcionales

### Extra: Ver la Especificación OpenAPI

Ve a http://127.0.0.1:8000/openapi.json para ver la especificación OpenAPI en bruto. FastAPI la construye a partir de las anotaciones de tipos y los modelos; nunca la escribes a mano. Este fichero se puede:
- Importar en Postman (¡es lo siguiente que harás!)
- Usar para generar SDKs de cliente
- Compartir con otros desarrolladores

---

## Preguntas de Reflexión

Compara las dos experiencias y responde:

### Eficiencia de Tiempo
- **API sin documentar:** ¿Cuánto tardaste en entenderla? _______
- **API documentada:** ¿Cuánto tardaste en entenderla? _______
- **Tiempo ahorrado:** _______

### Confianza
- ¿Qué seguridad tenías al usar la API sin documentar? (1-10): _____
- ¿Qué seguridad tienes al usar la API documentada? (1-10): _____

### Experiencia de Desarrollo
- ¿Con cuál preferirías integrarte en un proyecto real?
- ¿Qué funciones concretas de Swagger UI te ayudaron más?
- ¿Podrías usar la API documentada sin preguntar nada a nadie?

### Impacto en el Mundo Real
- Si estuvieras construyendo una aplicación en producción, ¿de qué API te fiarías?
- ¿Cómo afectaría la documentación a la productividad de tu equipo?
- ¿Qué pasa cuando la API cambia?

---

## Ideas Clave

### Lo Que Acabas de Vivir:

**Sin documentación:**
- Prueba y error
- Tiempo perdido adivinando
- Dudas sobre si lo has visto todo
- Miedo a dejarte funcionalidades
- Necesidad de preguntar constantemente al desarrollador

**Con Swagger/OpenAPI:**
- Exploración por tu cuenta
- Esquemas y ejemplos claros
- Pruebas interactivas
- Confianza en que está todo
- Integración sin depender de nadie

### Por Qué Importa:

En los proyectos reales:
- Las APIs cambian con frecuencia
- Se integran varios equipos (frontend, móvil, partners)
- La documentación tiene que ir sincronizada con el código
- A menudo se incorporan desarrolladores nuevos

**OpenAPI resuelve todo esto porque:**
- Genera la documentación a partir del código (¡nunca se desincroniza!)
- Ofrece un formato estándar (funciona con todas las herramientas)
- Permite pruebas interactivas (desarrollo más rápido)
- Crea un contrato (frontend y backend alineados)

---

## Siguientes Pasos

Ahora que has visto el valor de la documentación de una API, veamos cómo se integra con herramientas que ya usas.

**Continúa con la Parte 2: Integración con Postman**
