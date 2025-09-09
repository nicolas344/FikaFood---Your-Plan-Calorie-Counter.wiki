# REGLAS DE PROGRAMACIÓN - PROYECTO FIKAFOOD

## Tu Plan de Calorías Personalizado - Guía de Desarrollo

## 1. Principios Fundamentales de Ingeniería de Software

###  DRY (Don't Repeat Yourself)
- Evitaremos duplicación de código en toda la aplicación
- La lógica reutilizable debe encapsularse en servicios, hooks personalizados o métodos de modelo
- **Ejemplo:** `ChatbotService` para manejo de IA, `AuthContext` para autenticación global
- Los componentes React comunes (`Button`, `Input`, `Select`) se reutilizan en toda la app

###  ETC (Easy to Change)
- Código modular que permita modificaciones sin efectos secundarios
- Separación clara entre frontend (React) y backend (Django API)
- Configuración centralizada en `settings.py` y variables de entorno
- API RESTful que permite cambios independientes en frontend/backend

###  Simplicidad
- Preferimos soluciones claras sobre complejas
- Serializers específicos por función (registro, login, perfil)
- Componentes React con responsabilidad única
- Lógica de negocio en servicios separados

---

## 2. Reglas Específicas para Django REST Framework

### 2.1  MODELOS (Capa de Datos)

#### Nomenclatura
- **Clases:** PascalCase singular: `User`, `FoodRegister`, `FoodItem`, `Conversation`
- **Campos:** Descriptivos: `total_calories`, `ai_description`, `estimated_weight`

#### Método `__str__`
- **OBLIGATORIO** en todos los modelos
- Debe retornar representación legible
- **Ejemplo:** `f"{self.user.email} - {self.created_at.strftime('%Y-%m-%d')}"`

#### Propiedades Calculadas
- Usar `@property` para campos derivados: `age`, `full_name`, `has_nutrition_goals`
- Métodos para lógica compleja: `get_nutrition_summary()`, `macros_distribution()`

#### Validaciones
- Usar validators de Django: `MinValueValidator`, `MaxValueValidator`
- Validaciones de negocio en `clean()` methods
- Choices para campos con valores limitados

#### Base de Datos
- Toda interacción vía ORM Django, **NO SQL directo**
- Usar `related_name` para relaciones: `related_name='food_registers'`
- `ForeignKey` con `on_delete` apropiado (`CASCADE`, `PROTECT`, etc.)

---

### 2.2  SERIALIZERS (Capa de Validación)

#### Responsabilidad Única
Un serializer por función específica:
- `UserRegistrationSerializer` - para registro
- `UserLoginSerializer` - para autenticación  
- `UserProfileSerializer` - para mostrar perfil
- `UserUpdateSerializer` - para actualización

#### Validaciones
- Método `validate()` para validaciones complejas
- `clean_<campo>()` para validaciones específicas
- Mensajes de error claros en español
- Rangos apropiados: `min_value`, `max_value`

#### Campos Especiales
- `write_only=True` para contraseñas
- `read_only=True` para campos calculados
- `SerializerMethodField` para lógica compleja

####  Seguridad
- **Nunca retornar contraseñas** en responses
- Validar contraseñas con `validate_password`
- Sanitizar inputs del usuario

---

### 2.3  VISTAS (Capa Lógica/Controladora)

#### Tipos de Vistas
- **ViewSets** para CRUD completo (`FoodRegisterViewSet`)
- **APIView** para lógica personalizada (`UserLoginView`)
- **@api_view** para endpoints simples (`daily_summary`)

#### Responsabilidad Única
- Cada vista maneja una funcionalidad específica
- Separar crear, leer, actualizar, eliminar
- **Ejemplo:** `UserRegistrationView` solo para registro

####  Permisos
- **SIEMPRE** definir `permission_classes`
- `IsAuthenticated` para endpoints privados
- `AllowAny` para registro/login
- Custom permissions para admin (`is_superuser`)

####  Manejo de Errores
- `try/except` para operaciones que pueden fallar
- `Response` con status codes apropiados
- Mensajes de error informativos
- Logging para errores importantes

####  Documentación
- Docstrings en todas las vistas
- Describir qué hace, qué recibe, qué retorna

---

### 2.4 SERVICIOS (Lógica de Negocio)

#### Separación de Responsabilidades
- `ChatbotService` para interacción con IA
- `GeminiAnalyzer` para análisis de imágenes
- Servicios stateless cuando sea posible

####  Manejo de APIs Externas
- Encapsular llamadas a APIs de terceros
- Manejo robusto de errores
- Configuración via variables de entorno
- Timeouts y reintentos apropiados

---

### 2.5  URLS (Configuración de Rutas)

#### Organización
- Un `urls.py` por app con `app_name`
- URLs descriptivas en kebab-case
- Agrupación lógica de endpoints
- Versionado de API (`/api/v1/`)

#### Nombres
- Nombres descriptivos: `'user-profile'`, `'daily-summary'`
- Consistencia en naming: `list`, `detail`, `create`, `update`, `delete`

#### Estructura
```python
urlpatterns = [
    path('', views.ListView.as_view(), name='list'),
    path('create/', views.CreateView.as_view(), name='create'),
    path('<int:pk>/', views.DetailView.as_view(), name='detail'),
]
```

---

## 3. Reglas Específicas para React

### 3.1  COMPONENTES

#### Estructura de Archivos
- **PascalCase** para componentes: `LoginForm.jsx`, `UserProfile.jsx`
- Agrupación por funcionalidad en carpetas
- `Index.js` para re-exports cuando sea apropiado

#### Componentes Funcionales
- **SOLO componentes funcionales**, no clases
- Hooks para manejo de estado
- Props con destructuring
- PropTypes o TypeScript para validación

#### Responsabilidad Única
- Un componente = una responsabilidad
- Componentes pequeños y reutilizables
- Separar lógica de presentación

---

### 3.2  HOOKS Y ESTADO

#### Estado Local vs Global
- `useState` para estado del componente
- Context para estado global (autenticación)
- `useReducer` para estado complejo

#### Custom Hooks
- Extraer lógica reutilizable
- Prefix con 'use': `useAuth`, `useApi`
- Return objetos con nombres descriptivos

#### useEffect
- Arrays de dependencias correctos
- Cleanup functions cuando sea necesario
- Efectos específicos por responsabilidad

---

### 3.3  SERVICIOS DE API

#### Organización
- Un archivo por dominio: `authService.js`, `registerService.js`
- Clases estáticas para agrupación
- Métodos `async/await`

#### Interceptors
- Configurar tokens automáticamente
- Refresh tokens transparente
- Manejo global de errores

#### Response Normalization
- Estructura consistente de respuestas
- `{ success: boolean, data?: any, error?: string }`
- Manejo de diferentes status codes

---

### 3.4  ESTILOS (TAILWIND CSS)

#### Consistencia
- **Solo Tailwind CSS**, evitar CSS personalizado
- Clases utilitarias descriptivas
- Responsive design obligatorio

#### Componentes Base
- `Button`, `Input`, `Select` con props estándar
- Variantes predefinidas: `primary`, `outline`, `danger`
- Estados: `loading`, `disabled`, `error`

#### Colores y Espaciado
- Paleta de colores consistente
- Espaciado estándar de Tailwind
- Dark mode ready (futuro)

---

## 4. Reglas de Autenticación y Seguridad

###  JWT Tokens
- Access tokens de corta duración (60 min)
- Refresh tokens de larga duración (7 días)
- Rotation automática de tokens
- Blacklisting al logout

### Validación
- Validación en **FRONTEND Y BACKEND**
- Sanitización de todos los inputs
- Rate limiting para APIs sensibles

### Permisos
- Verificación de permisos en cada endpoint
- Separación admin/usuario regular
- Protección de rutas sensibles

---

