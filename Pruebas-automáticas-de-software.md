# Testeo del Backend de Professions Checker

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
python manage.py test professions
Found 3 test(s).
Creating test database for alias 'default'...
System check identified no issues (0 silenced).
.{}
..
----------------------------------------------------------------------
Ran 3 tests in 0.046s

OK
Destroying test database for alias 'default'...
