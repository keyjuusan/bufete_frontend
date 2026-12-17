
**Es una práctica totalmente estándar y muy recomendada en proyectos reales de Django + DRF.** De hecho, la clase [DjangoModelPermissions](https://www.django-rest-framework.org/api-guide/permissions/) viene incluida de forma nativa en Django REST Framework precisamente para conectar el sistema de Grupos y Permisos de Django con la API.

### Por qué se usa tanto en producción?

- **Una única fuente de verdad (DRY):** No tienes que programar lógica de permisos por duplicado (una vez para el panel administrativo y otra vez en código para tus endpoints). Lo que configuras en un `Group` desde el Django Admin aplica al instante tanto en el panel como en la API.
- **Escalabilidad sin tocar código:** Si mañana creas un nuevo rol (por ejemplo, `"Asistente Legal"`) y decides que ahora también puede editar clientes pero no eliminarlos, solo marcas la casilla en el Admin y la API se actualiza sola sin necesidad de desplegar código nuevo.
- **Integración automática con `ModelViewSet`:** Como `DjangoModelPermissions` lee el `queryset` del ViewSet, deduce automáticamente qué modelo estás consultando y verifica los permisos exactos (`view_`, `add_`, `change_`, `delete_`) de ese modelo.

### ¿Cuándo se combina con permisos personalizados?

En sistemas reales, lo habitual es usar **ambos enfoques según el caso**:

1. **Permisos por modelo (`PermisosDeModeloEstrictos`):** Se usa en el 80% de los CRUDs estándar (expedientes, clientes, empleados, facturas), donde el acceso depende de si el rol puede ver, crear, editar o borrar registros.
2. **Permisos personalizados (`BasePermission`):** Se reservan para acciones de negocio que no son un CRUD directo (por ejemplo, _"Aprobar un presupuesto"_, _"Exportar reporte financiero"_ o _"Solo puede editar los expedientes asignados a su propio empleado"_).