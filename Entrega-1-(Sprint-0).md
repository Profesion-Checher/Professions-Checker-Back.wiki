# Proyecto: Professions Checker  
**Versión 1.0**

---

## Tabla de Contenidos

- [Sección 1. Generalidades del proyecto](#sección-1-generalidades-del-proyecto)
  - [1.1 Descripción del problema y su solución (software)](#11-descripción-del-problema-y-su-solución-software)
  - [1.2 Personas y roles del proyecto](#12-personas-y-roles-del-proyecto)
  - [1.3 Público objetivo y contexto](#13-público-objetivo-y-contexto)
  - [1.4 Descripción del proceso de interacción](#14-descripción-del-proceso-de-interacción)
  - [1.5 Glosario de términos](#15-glosario-de-términos)
- [Sección 2. Determinación de necesidades](#sección-2-determinación-de-necesidades)
- [Sección 3. User Story Mapping y backlog de producto](#sección-3-user-story-mapping-y-backlog-de-producto)
  - [3.1 Story mapping](#31-story-mapping)
  - [3.2 Backlog de producto](#32-backlog-de-producto)
- [Sección 4. Sprint Backlog](#sección-4-sprint-backlog)
- [Sección 5. Prototipos iniciales](#sección-5-prototipos-iniciales)

### Tablas de contenido para Anexos y Elementos Gráficos

- Anexo 1. Story mapping  
- Anexo 2. Backlog  
- Anexo 3. Mockup página de inicio  
- Anexo 4. Mockup página de inicio de sesión  
- Anexo 5. Mockup página de ver salarios  

---

## Sección 1. Generalidades del proyecto

### 1.1 Descripción del problema y su solución (software)

Se requiere una herramienta para analizar la oferta y la demanda de las distintas carreras y especializaciones dentro de las profesiones afines con la tecnología.  
Actualmente, los estudiantes y profesionales enfrentan dificultades para identificar qué campos dentro del desarrollo tecnológico tienen mayor demanda en el mercado, cuáles ofrecen mejores salarios y qué tendencias emergentes están moldeando la industria.

Para abordar este problema, se propone el desarrollo de un programa basado en inteligencia artificial (IA) que recopile y analice información de diversas fuentes, como bases de datos y sitios web.  
Esta herramienta permitirá generar un análisis preciso del estado actual del mercado laboral, brindando a los usuarios datos relevantes sobre las especializaciones más solicitadas, mejor remuneradas y en crecimiento.

---

### 1.2 Personas y roles del proyecto

| Persona                    | Contacto                                   | Rol               |
|---------------------------|--------------------------------------------|-------------------|
| José Miguel Burgos Cuartas | 3012418981 / jmburgoc@eafit.edu.co         | Scrum Master      |
| Miguel Ángel Díaz Valencia | 3044939765 / madiazv1@eafit.edu.co         | Arquitecto        |
| Marcela Londoño León       | 3041065984 / mlondonol@eafit.edu.co        | Tester            |
| Jerónimo Velásquez Escobar | 3122970274 / jvelasquee@eafit.edu.co       | Desarrollador     |
| Mateo Rios                 | mriosqu@eafit.edu.co                       | Cliente/Product Owner |

---

### 1.3 Público objetivo y contexto

El sistema está diseñado para ser utilizado por diferentes grupos de usuarios:

- **Estudiantes de carreras afines a la tecnología**
  - Consultan información sobre carreras más demandadas.
  - Analizan tendencias sobre especializaciones mejor remuneradas.
  - Usan el sistema para tomar decisiones académicas.

- **Profesionales en tecnología y recién graduados**
  - Buscan redirigir su carrera hacia áreas con mayor demanda.
  - Comparan salarios y oportunidades.
  - Identifican tecnologías emergentes.

- **Empresas y reclutadores**
  - Acceden a estadísticas sobre disponibilidad de profesionales.
  - Evalúan escasez de talento.
  - Comparan tendencias salariales.

---

### 1.4 Descripción del proceso de interacción

#### Usuario (No administrador)

1. **Ingreso a la página:** accede y explora las opciones disponibles.
2. **Exploración de carreras:**
   - Puede seleccionar "No sé qué estudiar".
   - El sistema muestra programas recomendados.
   - Consulta universidades y puede iniciar postulación.
3. **Búsqueda de maestrías o especializaciones:**
   - Accede a "Maestrías" o "Especialidades".
   - Visualiza opciones destacadas y universidades que las ofrecen.

#### Administrador

- Observa datos recopilados.
- Accede a gráficas y resultados.
- Plantea estrategias basadas en datos.

---

### 1.5 Glosario de Términos

- **Inteligencia Artificial:** Conjunto de algoritmos para emular capacidades humanas.
- **Oferta:** Cantidad de personas que ofrecen su trabajo.
- **Demanda:** Cantidad de trabajadores buscados por empresas.
- **Tecnología:** Conocimientos y técnicas aplicadas a la solución de problemas.
- **Tendencia:** Inclinación hacia fines determinados.
- **Mercado laboral:** Punto de encuentro entre oferta y demanda de empleo.
- **Salario:** Remuneración económica por servicios prestados.
- **Industria:** Actividades económicas de producción y distribución.

---

## Sección 2. Determinación de necesidades

### SESIÓN #1 — FECHA: 07/02/
![WhatsApp Image 2025-02-07 at 10 52 03](https://github.com/user-attachments/assets/eace1507-7159-4f66-8328-58f1d794e892)
25
- **Técnica usada:** Búsqueda de casos de uso, lluvia de ideas.
- **Conflictos Presentados:** Falta de enfoque en la problemática.
- **Tema tratado:** Buscar enfoque objetivo y herramientas útiles.
- **Implicados:**  
  - Mateo Rios  
  - José Miguel Burgos Cuartas  
  - Miguel Ángel Díaz Valencia  
  - Marcela Londoño León  
  - Jerónimo Velásquez Escobar

---

### 2.2 Exploración de antecedentes y aplicaciones similares

- **Observaciones:**
  - Muchas aplicaciones son blogs con recomendaciones basadas en datos.
  - Otras usan formularios para crear rutas personalizadas.
  - Algunas se enfocan en sugerir universidades.

- **Ejemplos:**
  - BLOG: [Las 10 carreras con mayor demanda](https://universidadesyprofesiones.com/actualidad/las-10-carreras-con-mayor-demanda-en-el-mercado-laboral)
  - ENCUESTA: [Test vocacional](https://logrosperu.com/test-vocacional)
  - UNIVERSIDAD: [Estudiar después del bachillerato](https://www.emagister.com/blog/titulaciones/bachillerato/estudiar-despues-bachillerato/)

---

## Sección 3: User Story Mapping y backlog de producto

### 3.1 Story mapping
![User Story Map (Basic)](https://github.com/user-attachments/assets/7b37227c-812f-463e-8d22-8b3620a3bb4b)
- **Enlace:** [Anexo 1 - Miro](https://miro.com/welcomeonboard/QXFkNEVUS3hRc3M0Y2F5aDEvTDZmMCtnU09LajhZQnI4N1k3SVRsN3dGb0JCL01ybkVoaldNc2h1a3VxUDQzNGtEV2k1Tk1mYkFsMk9wa1h5aDBIdDg4d2h0MVhuODJGNmpFYmljMVBQajRraU1waVJtOUlmNVpHNzl1bkQrakl0R2lncW1vRmFBVnlLcVJzTmdFdlNRPT0hdjE=?share_link_id=665303902898)

---

### 3.2 Backlog de producto

<img width="499" alt="Captura de pantalla 2025-05-27 a la(s) 6 01 15 p m" src="https://github.com/user-attachments/assets/e24bf91d-16d8-4a34-85db-e8dc34b3a323" />

- **Enlace:** [Anexo 2 - GitHub Projects](https://github.com/orgs/Profesion-Checher/projects/1/views/1)

---

## Sección 4: Sprint Backlog

Para el sprint 1 se tiene descripción, criterios de aceptación e integrantes asignados.  
Más detalles en el siguiente enlace:

- [Sprint Backlog - GitHub Projects](https://github.com/orgs/Profesion-Checher/projects/1/views/1)

---

## Sección 5: Prototipos/Mockups

<img width="551" alt="Captura de pantalla 2025-05-27 a la(s) 5 56 40 p m" src="https://github.com/user-attachments/assets/e5a9b65e-9ffc-4c6d-bac1-0fbd4dbb4510" />

- Anexo 3. Mockup página de inicio.

<img width="546" alt="Captura de pantalla 2025-05-27 a la(s) 5 58 47 p m" src="https://github.com/user-attachments/assets/c2172b31-c85b-4cdf-aaa3-7680008a86dd" />

- Anexo 4. Mockup página de inicio de sesión.


<img width="416" alt="Captura de pantalla 2025-05-27 a la(s) 6 00 37 p m" src="https://github.com/user-attachments/assets/8b2589e1-c765-4c9a-8560-446d4571a6d2" />

- Anexo 5. Mockup página de ver salarios.
