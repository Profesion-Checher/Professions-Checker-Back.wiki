# Testeo del Backend de Professions Checker
---

# Testeo del Backend **Professions**
Cada parte del backend (modelo, serializador y API) tiene su propio test para garantizar que la información se procese correctamente y que la lógica de la aplicación funcione como se espera.

---

## Tests por Componente

### ProfessionModel (models.py)

Este modelo representa la estructura de una profesión en la base de datos. Se realizaron los siguientes tests:

Crea una instancia válida del modelo Profession.  
Este test garantiza que se puede crear una profesión con todos los campos necesarios correctamente definidos.

- Nombre de la profesión.
- Salario actual como número decimal.
- Lista de salarios futuros.
- Lista de empresas asociadas.
- Nivel de experiencia.

---

### ProfessionSerializer (serializers.py)

Este serializador convierte datos JSON a objetos del modelo `Profession` y viceversa. Se validaron los siguientes aspectos:

Acepta datos válidos y los serializa correctamente.  
Verifica que se acepta un conjunto de datos bien formados y que se validan correctamente antes de guardar.

- El salario actual como cadena compatible con Decimal.
- Listas correctamente formateadas para salarios futuros y empresas.
- Nivel de experiencia como cadena.

Muestra errores si los datos son inválidos.  
Este test imprime los errores de validación si los datos no cumplen con los requisitos del serializador.

---

### Profession API (views.py)

La API permite interactuar con las profesiones a través de endpoints REST. Los tests incluyen:

`GET /api/professions/` devuelve estado 200.  
Verifica que el endpoint de lista (`profession-list`) responde correctamente con un código de estado HTTP 200.

Carga una profesión de ejemplo correctamente.  
Asegura que una profesión precargada en la base de datos de prueba es devuelta en la respuesta del API.

---

## Cómo ejecutar los tests

Desde la raíz del proyecto Django:

```bash
python manage.py test professions
```
Resultados:
```bash
Found 3 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
.{}
..
----------------------------------------------------------------------
Ran 3 tests in 0.046s

OK
Destroying test database for alias 'default'...
```

---

# Testeo del Backend de **AI Salary Predictor**

Cada parte del backend (vistas API) tiene su propio test para garantizar que la lógica de predicción y carga de datos funcione correctamente, y que las respuestas cumplan con el formato esperado.

---

## Tests por Componente

### API Views (`views.py`)

Las vistas permiten interactuar con el sistema de predicción de salarios a través de endpoints REST. Los tests se detallan a continuación:

---

#### `GET /api/ai/` devuelve estado 200 y contiene mensaje

Verifica que la vista de inicio del módulo AI (`ai_home`) responde con un estado HTTP 200 y contiene una clave `"message"` en el cuerpo de la respuesta.

- Código de estado esperado: `200 OK`  
- Clave esperada en `response.data`: `"message"`

---

#### `POST /api/ai/predict_salary/` con datos válidos retorna salario

Prueba que el endpoint `predict_salary` realiza la predicción correctamente al recibir un payload con:

- `job_title`: Título del trabajo (ej. `"Data Scientistt"`)
- `experience_level`: Nivel de experiencia (ej. `"SE"`)
- `work_year`: Año (ej. `2025`)

Verifica que:

- Código de estado: `200 OK`  
- Clave esperada en `response.data`: `"predicted_salary"`

---

#### `POST /api/ai/predict_salary_2/` con datos válidos retorna salario

Prueba similar al anterior, pero usando un segundo modelo de predicción (`predict_salary_2`) para verificar que también responde correctamente.

- Datos de entrada: `job_title`, `experience_level`, `work_year`  
- Salida esperada: Clave `"predicted_salary"` en la respuesta

---

#### `GET /api/ai/load_data/` carga los datos y retorna mensaje

Comprueba que la vista `load_data` carga correctamente los datos del primer modelo y devuelve confirmación.

- Código de estado esperado: `200 OK`  
- Mensaje esperado: `"Data loaded successfully"`

---

#### `GET /api/ai/load_data_2/` carga los datos del segundo modelo

Valida que el endpoint `load_data_2` carga correctamente los datos del segundo modelo y devuelve confirmación.

- Código de estado esperado: `200 OK`  
- Mensaje esperado: `"Data2 loaded successfully"`

---

## Cómo ejecutar los tests

Desde la raíz del proyecto Django (Professions-Checker-Back/aiModel):

```bash
python manage.py test
```
Resultados:
```bash
Found 5 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
.....
----------------------------------------------------------------------
Ran 5 tests in 0.052s

OK
Destroying test database for alias 'default'...
```
