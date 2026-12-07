# Clancy's Rewards

Aplicación móvil de fidelización de clientes para Clancy's Cork, un pub y restaurante en el centro de Cork, Irlanda. Está lista para publicarse en Google Play y en App Store. El cliente acumula visitas mostrando un código QR que el personal escanea, y canjea premios al llegar a la meta. La administración gestiona el menú, los premios y las promociones desde la misma app, y revisa indicadores de sus clientes.

Proyecto Capstone (PTY4614, sección 001V), Ingeniería en Informática, Duoc UC San Bernardo.

**Estado:** la API está desplegada en Render y la base de datos en MongoDB Atlas, ambas en Fráncfort (Unión Europea); la app de Android se compila en la nube con EAS Build y se instala en teléfonos reales.

## Integrante y roles

| Integrante | Roles |
|---|---|
| Andy Aravena Auquilen | Product Owner, Scrum Master y desarrollador (proyecto individual) |

La administración del local participa como referente del negocio para validar requerimientos y avances.

## Tecnologías

| Capa | Tecnología |
|---|---|
| App móvil | React Native con Expo (TypeScript) y expo-router, para Android e iOS |
| API | Python con FastAPI |
| Base de datos | MongoDB (driver Motor) |
| Autenticación | Correo y contraseña (bcrypt + JWT) e inicio de sesión con Google |
| Despliegue | Render (API) y MongoDB Atlas (base de datos), región Fráncfort |
| Compilación y publicación | EAS Build y EAS Submit (Expo): compilación en la nube para Android e iOS, sin Mac |
| Gestión | GitHub: código, backlog (issues) y evidencias |

## Arquitectura

Arquitectura cliente-servidor en tres capas. El detalle está en [Arquitectura](Fase%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/Arquitectura.docx) y el modelo de datos en [Modelo de datos](Fase%202/Evidencias%20Proyecto/Evidencias%20de%20sistema/Base%20de%20datos/Modelo_de_datos.docx). Para el despliegue se eligió Render (API y fotos del menú) y MongoDB Atlas (base de datos), todo en la Unión Europea, por ser la opción que mejor escala para el modelo de negocio; la comparación y los costos están en [Plataforma de despliegue](Fase%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/Plataforma_de_despliegue.docx).

```mermaid
flowchart LR
    APP["App móvil<br/>React Native + Expo"] -- "HTTPS + JSON (JWT)" --> API["API REST<br/>FastAPI"]
    API --> DB[("MongoDB<br/>12 colecciones")]
    APP -. "login con Google" .-> G["Google Sign-In"]
```

## Metodología

Se usó Scrum porque los requisitos de una app para un local real se descubren usándola: cada sprint termina con algo funcionando que se revisa con el local y la docente, y el sprint siguiente se ajusta con esa retroalimentación. El backlog se ordena dejando primero lo que impide publicar la app, después lo que usa el cliente y al final lo visual. Cada tarea es un issue de GitHub escrito como historia de usuario. Más detalle en [Metodología y backlog](Fase%202/Evidencias%20Proyecto/Evidencias%20de%20documentaci%C3%B3n/Metodologia_y_backlog.docx).

| Sprint | Semanas | Objetivo | Estado |
|---|---|---|---|
| Sprint 0 | 1 a 6 | Requisitos y diseño | Completado |
| Sprints 1 y 2 | 7 a 10 | Cuentas y visitas: registro, roles, tarjeta de socio y QR | Completado |
| Sprints 3 y 4 | 11 a 14 | Premios y panel: canje, menú, promociones y gráficos | Completado |
| Sprint 5 | 15 y 16 | Seguridad y RGPD | Completado |
| Sprint 6 | 17 y 18 | Nube y pruebas: Render, MongoDB Atlas y app Android | Completado |

## Cómo ejecutarlo localmente

Requisitos: Python 3.11 o superior, Node.js 20 o superior, MongoDB y la app Expo Go en un teléfono Android.

**Backend**

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env        # completar los valores (MongoDB, JWT, cuentas iniciales y CORS_ORIGINS)
uvicorn server:app --host 0.0.0.0 --port 8001
```

**Pruebas del backend**

```bash
cd backend
pip install -r requirements-dev.txt
pytest
```

Las pruebas crean una base de datos temporal en MongoDB, así que no tocan los datos reales.

**App**

```bash
cd frontend
yarn install
cp .env.example .env        # EXPO_PUBLIC_BACKEND_URL con la IP del computador, por ejemplo http://192.168.1.10:8001
npx expo start
```

Luego se escanea el QR de Expo con el teléfono. La primera vez que arranca, el backend crea las cuentas de dueño, encargado y mesero con las contraseñas definidas en el `.env`, y carga el menú real del local.

## Estructura del repositorio

```
clancys-rewards/
├── frontend/                          App móvil (React Native + Expo)
├── backend/                           API (FastAPI), pruebas y datos del menú
├── Fase 1/
│   ├── Evidencias Individuales/       1.1 Autoevaluación de competencias, 1.2 Diario de reflexión, 1.3 Autoevaluación
│   └── Evidencias Grupales/           Presentación idea de proyecto, 1.4 Formativa, 1.5 Definición del proyecto
├── Fase 2/
│   ├── Evidencias Individuales/       2.1 Diario de reflexión
│   ├── Evidencias Grupales/           2.4 Desarrollo del proyecto, planilla de evaluación de avance, 2.6 Informe final
│   └── Evidencias Proyecto/
│       ├── Presentación Proyecto.pptx
│       ├── Evidencias de documentación/   Matriz de requisitos, requisitos, arquitectura, metodología,
│       │                                  plataforma de despliegue y plan de publicación en tiendas
│       └── Evidencias de sistema/
│           ├── Aplicación/                Capturas de la app funcionando
│           └── Base de datos/             Modelo de datos
└── Fase 3/
    ├── Evidencias Individuales/       3.1 Diario de reflexión
    └── Evidencias Grupales/           Presentación final del proyecto
```

## Evidencias por fase

| Fase | Tipo | Documentos |
|---|---|---|
| 1 | Individuales | Aravena_Andy_1.1_APT122_AutoevaluacionCompetenciasFase1, Aravena_Andy_1.2_APT122_DiarioReflexionFase1, Aravena_Andy_1.3_APT122_AutoevaluacionFase1 |
| 1 | Grupales | Presentación idea de proyecto, 1.4_APT122_FormativaFase1, 1.5_GuiaEstudiante_Fase 1_Definicion Proyecto APT (Español) |
| 2 | Individuales | Aravena_Andy_2.1_APT122_DiarioReflexionFase2 |
| 2 | Grupales | 2.4_GuiaEstudiante_Fase 2_DesarrolloProyecto APT (Español), PLANILLA DE EVALUACIÓN AVANCE FASE 2, 2.6_GuiaEstudiante_Fase 2_Informe Final Proyecto APT (Español) |
| 2 | Proyecto | Presentación Proyecto; evidencias de documentación; evidencias de sistema (aplicación y base de datos) |
| 3 | Individuales | Aravena_Andy_3.1_APT122_DiarioReflexionFase3 |
| 3 | Grupales | Presentación Final del proyecto (Español) |
