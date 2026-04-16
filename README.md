# Simulador de Amortización e Inversiones 🏦

Un sistema integral para simular tablas de amortización (método francés y alemán) y gestionar inversiones en DPF (Depósito a Plazo Fijo). La aplicación incluye validación KYC (Know Your Customer) con reconocimiento facial y gestión de múltiples instituciones financieras.

## 📋 Tabla de Contenidos

- [Características](#características)
- [Tecnologías](#tecnologías)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Instalación](#instalación)
- [Uso](#uso)
- [API Endpoints](#api-endpoints)
- [Contribución](#contribución)

---

## ✨ Características

### Funcionalidades Principales

- **Simulador de Amortización**: Calcula tablas de amortización usando métodos francés y alemán
- **Gestión de Inversiones**: Simulación de inversiones en DPF con diferentes tipos y tasas
- **Autenticación y Autorización**: Sistema seguro con JWT y roles de usuario (admin/cliente)
- **Validación KYC**: Captura de fotos biométricas para verificación de identidad
- **Gestión de Instituciones**: Administración de múltiples instituciones financieras
- **Gestión de Tipos de Crédito**: Configuración de diferentes tipos de créditos
- **Descarga de PDFs**: Exportación de simulaciones en formato PDF
- **Generación de Reportes**: PDFs con tablas de amortización detalladas

### Roles de Usuario

- **Admin**: Gestión de instituciones, tipos de crédito, tipos de inversión y aplicaciones
- **Cliente**: Simulaciones, solicitud de créditos/inversiones y actualización de perfil

---

## 🛠️ Tecnologías

### Backend

- **FastAPI** (0.115.12): Framework web asincrónico
- **Python 3.10+**: Lenguaje de programación
- **SQLAlchemy** (2.0.40): ORM para base de datos
- **Alembic** (1.15.2): Migraciones de base de datos
- **Uvicorn** (0.34.0): Servidor ASGI
- **JWT/Jose**: Autenticación segura
- **Bcrypt**: Hash de contraseñas
- **Pillow + OpenCV**: Procesamiento de imágenes
- **Face Recognition**: Validación biométrica
- **ReportLab**: Generación de PDFs

### Frontend

- **Vue 3** (3.5.31): Framework JavaScript progresivo
- **TypeScript** (6.0.0): Tipado estático
- **Pinia** (3.0.4): Gestión de estado
- **Vue Router** (5.0.4): Enrutamiento
- **Element Plus** (2.13.7): Componentes UI
- **Axios** (1.15.0): Cliente HTTP
- **Vite** (8.0.3): Bundler y dev server

### Base de Datos

- **PostgreSQL 16**: Base de datos relacional

### Infraestructura

- **Docker & Docker Compose**: Containerización

---

## 📁 Estructura del Proyecto

```
proyecto-amortizacion/
├── backend/
│   ├── app/
│   │   ├── models/              # Modelos SQLAlchemy
│   │   │   ├── user.py
│   │   │   ├── amortization.py
│   │   │   ├── credit_type.py
│   │   │   ├── institution.py
│   │   │   ├── investment.py
│   │   │   ├── investment_type.py
│   │   │   └── indirect_charge.py
│   │   ├── routers/             # Endpoints API
│   │   │   ├── auth.py          # Autenticación
│   │   │   ├── amortization.py  # Simulaciones de créditos
│   │   │   ├── investments.py   # Gestión de inversiones
│   │   │   ├── credits.py       # Solicitudes de crédito
│   │   │   ├── institution.py   # Instituciones financieras
│   │   │   └── kyc.py           # Validación de identidad
│   │   ├── services/            # Lógica de negocio
│   │   │   ├── auth.py
│   │   │   ├── amortization.py
│   │   │   └── investment.py
│   │   ├── schemas/             # Validación de datos (Pydantic)
│   │   ├── utils/               # Utilidades
│   │   │   ├── face_utils.py    # Procesamiento biométrico
│   │   │   └── pdf_generator.py # Generación de PDFs
│   │   ├── config.py            # Configuración
│   │   ├── database.py          # Conexión a BD
│   │   └── main.py              # Aplicación principal
│   ├── alembic/                 # Migraciones de BD
│   │   └── versions/
│   ├── requirements.txt
│   └── alembic.ini
├── frontend/
│   ├── src/
│   │   ├── views/               # Páginas principales
│   │   │   ├── LoginView.vue    # Inicio de sesión
│   │   │   ├── RegisterView.vue # Registro
│   │   │   ├── admin/           # Vistas administrador
│   │   │   │   ├── ApplicationsView.vue
│   │   │   │   ├── ChargesView.vue
│   │   │   │   ├── CreditTypesView.vue
│   │   │   │   ├── InstitutionView.vue
│   │   │   │   └── InvestmentTypesView.vue
│   │   │   └── client/          # Vistas cliente
│   │   │       ├── AmortizationView.vue
│   │   │       ├── InvestmentView.vue
│   │   │       ├── InvestmentApplyView.vue
│   │   │       └── ProfileView.vue
│   │   ├── components/          # Componentes reutilizables
│   │   ├── layouts/             # Layouts principales
│   │   │   ├── AdminLayout.vue
│   │   │   └── ClientLayout.vue
│   │   ├── stores/              # Estado global (Pinia)
│   │   │   ├── auth.ts
│   │   │   ├── institution.ts
│   │   │   └── counter.ts
│   │   ├── api/                 # Clientes API
│   │   ├── types/               # Tipos TypeScript
│   │   ├── assets/              # Estilos y recursos
│   │   ├── router/              # Configuración de rutas
│   │   ├── App.vue              # App principal
│   │   └── main.ts              # Entry point
│   ├── package.json
│   ├── vite.config.ts
│   └── tsconfig.json
├── docker-compose.yml           # Orquestación de servicios
└── README.md                    # Este archivo
```

---

## 🚀 Instalación

### Requisitos Previos

- **Docker** y **Docker Compose** instalados
- **Node.js** 20.19.0+ o 22.12.0+ (para desarrollo sin Docker)
- **Python** 3.10+ (para desarrollo del backend)

### Con Docker (Recomendado)

1. **Clonar el repositorio**

   ```bash
   git clone <tu-repositorio>
   cd proyecto-amortizacion
   ```

2. **Levantar los servicios**

   ```bash
   docker-compose up -d
   ```

   Esto iniciará:
   - PostgreSQL en localhost:5432
   - Backend FastAPI en http://localhost:8000
   - Frontend Vite en http://localhost:5173

3. **Ejecutar migraciones de BD**
   ```bash
   # Desde la carpeta del backend
   cd backend
   alembic upgrade head
   ```

### Instalación Local

#### Backend

1. **Crear un ambiente virtual**

   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   ```

2. **Instalar dependencias**

   ```bash
   pip install -r requirements.txt
   ```

3. **Configurar variables de entorno**

   ```bash
   cp .env.example .env
   # Editar .env con tus valores
   ```

4. **Ejecutar migraciones**

   ```bash
   alembic upgrade head
   ```

5. **Ejecutar servidor**
   ```bash
   uvicorn app.main:app --reload
   ```

#### Frontend

1. **Instalar dependencias**

   ```bash
   cd frontend
   npm install
   ```

2. **Ejecutar servidor de desarrollo**

   ```bash
   npm run dev
   ```

3. **Ver en el navegador**
   - Abre http://localhost:5173

---

## 📖 Uso

### 1. Registro e Inicio de Sesión

- Ve a `/login` para iniciar sesión
- Ve a `/register` para crear una nueva cuenta
- Se asignarán roles según el tipo de usuario

### 2. Como Cliente

#### Simulador de Amortización

- Navega a **Simulación > Amortización**
- Ingresa parámetros: capital, tasa anual, período
- Selecciona método: **Francés** (cuotas iguales) o **Alemán** (decrecientes)
- Visualiza la tabla de amortización
- Descarga el PDF con la tabla

#### Inversiones

- Navega a **Inversión > DPF**
- Selecciona tipo de inversión y plazo
- Ingresa monto principal
- Visualiza proyección de ganancias
- Solicita la inversión (requiere validación KYC)

#### Validación KYC (Know Your Customer)

- Accede a tu perfil
- Completa información biométrica
- Captura foto clara de tu rostro
- Sistema valida automáticamente

### 3. Como Administrador

#### Gestión de Instituciones

- Navega a **Administración > Instituciones**
- Crea, edita o elimina instituciones financieras
- Configura parámetros por institución

#### Tipos de Crédito

- Navega a **Administración > Tipos de Crédito**
- Define nuevos tipos de crédito disponibles
- Configura limites y tasas por defecto

#### Tipos de Inversión

- Navega a **Administración > Tipos de Inversión**
- Crea nuevos tipos de DPF
- Configura tasas y plazos

#### Revisión de Solicitudes

- Navega a **Administración > Solicitudes**
- Revisa solicitudes pendientes
- Aprueba o rechaza

---

## 🔌 API Endpoints

### Autenticación

| Método | Endpoint             | Descripción             |
| ------ | -------------------- | ----------------------- |
| POST   | `/api/auth/register` | Registrar nuevo usuario |
| POST   | `/api/auth/login`    | Iniciar sesión          |
| POST   | `/api/auth/refresh`  | Refrescar token JWT     |

### Amortización

| Método | Endpoint                      | Descripción                    |
| ------ | ----------------------------- | ------------------------------ |
| POST   | `/api/amortization/calculate` | Calcular tabla de amortización |
| GET    | `/api/amortization/{id}`      | Obtener simulación guardada    |
| GET    | `/api/amortization`           | Listar todas las simulaciones  |

### Inversiones

| Método | Endpoint                     | Descripción                      |
| ------ | ---------------------------- | -------------------------------- |
| POST   | `/api/investments/calculate` | Calcular proyección de inversión |
| POST   | `/api/investments/apply`     | Solicitar inversión              |
| GET    | `/api/investments`           | Listar inversiones del usuario   |

### KYC

| Método | Endpoint                | Descripción           |
| ------ | ----------------------- | --------------------- |
| POST   | `/api/kyc/upload-photo` | Subir foto biométrica |
| GET    | `/api/kyc/status`       | Verificar estado KYC  |

### Instituciones

| Método | Endpoint                 | Descripción                    |
| ------ | ------------------------ | ------------------------------ |
| GET    | `/api/institutions`      | Listar instituciones           |
| POST   | `/api/institutions`      | Crear institución (admin)      |
| PUT    | `/api/institutions/{id}` | Actualizar institución (admin) |

### Créditos

| Método | Endpoint             | Descripción                   |
| ------ | -------------------- | ----------------------------- |
| GET    | `/api/credits/types` | Listar tipos de crédito       |
| POST   | `/api/credits/apply` | Solicitar crédito             |
| GET    | `/api/credits`       | Listar solicitudes de crédito |

---

## 🔐 Autenticación

El sistema usa **JWT (JSON Web Tokens)** para seguridad:

1. Usuario inicia sesión con email y contraseña
2. Backend retorna token JWT en header `Authorization: Bearer <token>`
3. Frontend almacena el token en localStorage
4. Todas las peticiones incluyen el token
5. Backend valida el token en cada endpoint protegido

---

## 📊 Métodos de Amortización

### Método Francés

- **Cuotas constantes** a lo largo del período
- Interés decreciente, capital creciente
- Fórmula: $C = P \cdot \frac{r(1+r)^n}{(1+r)^n-1}$

### Método Alemán

- **Interés sobre saldo decreciente**
- Cuotas decrecientes
- Mejor para el acreedor

---

## 🧪 Testing

### Backend

```bash
cd backend
pytest
```

### Frontend

```bash
cd frontend
npm run test
```

---

## 📝 Notas de Desarrollo

### Variables de Entorno Backend (.env)

```
DATABASE_URL=postgresql://postgres:password@localhost:5432/amortizaciones_db
SECRET_KEY=your-secret-key-here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
UPLOAD_DIR=./uploads
```

### Variables de Entorno Frontend (.env)

```
VITE_API_URL=http://localhost:8000/api
```

---

## 🤝 Contribución

1. Haz fork del proyecto
2. Crea una rama para tu característica (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo licencia MIT. Ver archivo `LICENSE` para más detalles.

---

## 📞 Contacto y Soporte

Para preguntas o problemas, abre un Issue en el repositorio.

---

**Última actualización**: Abril 2026
