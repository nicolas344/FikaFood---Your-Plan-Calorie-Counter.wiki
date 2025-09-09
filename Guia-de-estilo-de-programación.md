## 1. Arquitectura general del proyecto 

- Backend: Django REST Framework (API)
- Frontend: React + Vite
- Base de datos: SQLite (desarrollo) / PostgreSQL (producción)
- Autenticación: JWT tokens
- Estilo: Tailwind CSS

## 2. Convenciones de nomenclatura

### Backend (Python/Django):
- Clases: PascalCase
  Ejemplo: UserRegistrationSerializer, NutritionGoalsSerializer

- Funciones y variables: snake_case
  Ejemplo: get_dietary_info, password_confirm

- Constantes: UPPER_SNAKE_CASE
  Ejemplo: MAX_WATER_GOAL = 5000, MIN_CALORIES = 800

- URLs: kebab-case (/api/meal-plans/, /user-profile/)


### Frontend (JavaScript/React):
- Componentes: PascalCase
  Ejemplo: UserRegistrationForm, LoginForm

- Variables y funciones: camelCase
  Ejemplo: handleSubmit, userProfile

## 3. Estructura de archivos

### Backend:
```
app_name/
├── __init__.py
├── models.py          # Modelos de datos
├── serializers.py     # Serializers para API
├── views.py          # Vistas y lógica
├── urls.py           # URLs del app
├── admin.py          # Configuración admin
├── services.py       # Lógica de negocio
└── migrations/       # Migraciones de BD
```

### Frontend:
```
src/
├── components/       # Componentes reutilizables
│   ├── auth/        # Componentes de autenticación
│   ├── common/      # Componentes comunes
│   └── feature/     # Componentes específicos
├── pages/           # Páginas principales
├── services/        # Servicios API
├── context/         # Context providers
└── assets/          # Recursos estáticos
```

## 4. Documentación y comentarios

Ejemplo de Serializer documentado:

```python
class UserRegistrationSerializer(serializers.ModelSerializer):
    """
    Serializer para registro de usuarios.
    Valida contraseñas y crea usuarios con perfil completo.
    """
    password = serializers.CharField(write_only=True, validators=[validate_password])
    password_confirm = serializers.CharField(write_only=True)
    
    def validate(self, attrs):
        """Valida que las contraseñas coincidan."""
        if attrs['password'] != attrs['password_confirm']:
            raise serializers.ValidationError("Las contraseñas no coinciden")
        return attrs
```

## 5. Validaciones y manejo de errores

- Usar min_value y max_value para validaciones numéricas
- Mensajes de error claros en español
- Validaciones personalizadas en el método validate()

## 6. Configuración de campos

- Campos de solo lectura: usar read_only=True o read_only_fields
- Campos de solo escritura: usar write_only=True
- Campos calculados: usar SerializerMethodField()

## 7. Separación de responsabilidades

Crear serializers específicos por función:
- UserRegistrationSerializer: Para registro
- UserLoginSerializer: Para autenticación
- UserUpdateSerializer: Para actualización
- UserProfileSerializer: Para mostrar perfil completo
- UserSerializer: Para listados básicos

## 8. Buenas prácticas implementadas 

- Validación de contraseñas usando validate_password de Django
- Campos de contraseña como write_only=True
- Uso de SerializerMethodField para lógica compleja
- Separación clara de responsabilidades
- Validaciones personalizadas con mensajes en español
- Rangos de validación realistas para campos numéricos
- Campos calculados como ReadOnlyField

## 9. Implementacion en el proyecto

Como se usa en FikaFood:

- Separación clara entre serializers de entrada y salida
- Validación robusta de datos de usuario
- Campos calculados para información derivada (edad, nombre completo)
- Manejo seguro de contraseñas
- Validaciones específicas del dominio (rangos nutricionales)
- Mensajes de error comprensibles para el usuario final

Esta guía asegura consistencia, mantenibilidad y escalabilidad en el proyecto FikaFood.