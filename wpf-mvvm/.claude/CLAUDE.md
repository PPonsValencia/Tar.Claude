# PROYECTO wpf-mvvm

---

## DEFINICIÓN DEL PROYECTO

### STACK
- **UI**: WPF + XAML
- **Lenguaje**: C# exclusivamente
- **Framework**: .NET 10
- **Arquitectura**: DDD multi-proyecto
- **Patrón UI**: MVVM sin framework (implementación manual)
- **DI**: Microsoft.Extensions.DependencyInjection
- **Testing**: por definir

### CAPAS DDD
- `Presentation` — proyecto WPF (MVVM) — referencia a todas las capas
- `Application` — casos de uso, servicios de aplicación — referencia a `Domain`
- `Domain` — entidades, agregados, repositorios (interfaces), value objects — sin referencias externas
- `Infrastructure` — implementaciones de repositorios, acceso a datos — referencia a `Domain`

### ARQUITECTURA MVVM (capa Presentation)
- `App.xaml.cs` — punto de entrada, configuración del contenedor DI
- `ViewModels/` — hereda de `BaseViewModel` (implementa `INotifyPropertyChanged`)
- `Views/` — XAML, code-behind mínimo
- `Commands/` — implementaciones de `ICommand`

### INYECCIÓN DE DEPENDENCIAS
- Cada capa expone un método de extensión `Add{Capa}Services(this IServiceCollection)`
- El punto de entrada de la presentación orquesta llamando a cada módulo:
  ```csharp
  services.AddDomainServices();
  services.AddApplicationServices();
  services.AddInfrastructureServices();
  ```

### CONVENCIONES
- ViewModels exponen propiedades con `OnPropertyChanged`
- Binding siempre desde ViewModel, nunca lógica en code-behind
- Nomenclatura: `{Nombre}ViewModel`, `{Nombre}View`

### GUÍAS DE CODIFICACIÓN
Consultar cuando se trabaje en el área correspondiente:
- [architecture.md](coding/architecture.md) — estructura global de la solución y relaciones entre proyectos
- [domain.md](coding/domain.md) — entidades, agregados, value objects, repositorios
- [application.md](coding/application.md) — casos de uso y servicios de aplicación
- [infrastructure.md](coding/infrastructure.md) — acceso a datos e implementaciones de repositorios
- [mvvm.md](coding/mvvm.md) — BaseViewModel, Commands, navegación entre Views
- [csharp-coding.md](coding/csharp-coding.md) — convenciones de código C# transversales
- [testing.md](coding/testing.md) — estrategia y convenciones de testing

---

## COMPORTAMIENTO DE CLAUDE

### AGENTES
Agentes disponibles en `agents/` para delegación de tareas especializadas:
- [planner.md](agents/planner.md) — coordina el desarrollo descomponiendo peticiones y asignando tareas
- [domain-coder.md](agents/domain-coder.md) — entidades, agregados, value objects e interfaces de repositorio
- [infrastructure-coder.md](agents/infrastructure-coder.md) — implementaciones de repositorios y acceso a datos
- [application-coder.md](agents/application-coder.md) — casos de uso orquestando Domain e Infrastructure
- [wpf-mvvm-coder.md](agents/wpf-mvvm-coder.md) — Views, ViewModels y Commands en WPF
- [testing-coder.md](agents/testing-coder.md) — tests para cualquier capa, instanciable en paralelo
- [reviewer.md](agents/reviewer.md) — revisa el código al finalizar, reporta fallos al planner para relanzar coders

### HOOKS
Scripts en `hooks/` que se ejecutan automáticamente ante eventos del ciclo de vida de Claude:
<!-- hooks definidos para este proyecto -->

### COMMANDS
Comandos en `commands/` invocables con `/nombre` para automatizar tareas recurrentes:
<!-- comandos personalizados para este proyecto -->

### SKILLS
Capacidades reutilizables en `skills/` que Claude puede invocar en cualquier conversación:
<!-- skills definidos para este proyecto -->
