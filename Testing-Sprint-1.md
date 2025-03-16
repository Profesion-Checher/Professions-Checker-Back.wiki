# Testeo del Backend de Professions Checker

Cada módulo tiene su propio test para garantizar que la lógica del backend funcione correctamente y que la API responda como se espera.

## Tests por Modelo

### `test_models.py`
Este módulo prueba el modelo `Profession`. Se realizaron los siguientes tests:

- ✅ **Crea una profesión con datos válidos.**  
  *Este test verifica que se puede crear una instancia del modelo `Profession` con los datos esperados.*
  
  - `profession_name`: "Desarrollador Backend"
  - `current_salary`: 5056000.00
  - `future_salaries`: [750000, 800000, 850000]
  - `companies`: ["Tuya S.A."]
  - `experience`: "SR"

---

### `test_serializers.py`
Este módulo prueba la validación del serializer `ProfessionSerializer`. Se realizaron los siguientes tests:

- ✅ **Valida datos correctos.**  
  *Este test garantiza que el serializer acepta datos válidos y los considera correctos.*

---

### `test_views.py`
Este módulo prueba las vistas de la API con Django REST Framework. Los tests incluyen:

- ✅ **Lista las profesiones.**  
  *Verifica que la API responde con un código de estado `200` al listar las profesiones.*

  Ruta probada: `/api/professions/`

---
