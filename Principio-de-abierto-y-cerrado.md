El Principio Abierto Cerrado (OCP) es el principio SOLID que establece que las entidades de software (clases o métodos) deben estar abiertas para la extensión pero cerradas para la modificación.

Pero, ¿qué significa esto realmente?

Básicamente, debemos esforzarnos por escribir un código que no requiera modificaciones cada vez que un cliente cambia su solicitud. Proporcionar una solución en la que podamos ampliar el comportamiento de una clase (con la solicitud de ese cliente adicional) y no modificar esa clase, debería ser nuestro objetivo la mayor parte del tiempo.

# Ejemplo de calculadora de salario

Imaginemos que tenemos una tarea en la que necesitamos calcular el costo total de todos los salarios de los desarrolladores en una sola empresa. Por supuesto, vamos a simplificar este ejemplo y centrarnos en el tema requerido.

Para comenzar, primero vamos a crear la clase modelo:

```csharp
public class DeveloperReport
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Level { get; set; }
    public int WorkingHours { get; set; }
    public double HourlyRate { get; set; }
}
```

Una vez que hayamos creado nuestro modelo, podemos pasar a la función de cálculo de salarios:

```csharp
public class SalaryCalculator
{
    private readonly IEnumerable<DeveloperReport> _developerReports;
    public SalaryCalculator(List <DeveloperReport> developerReports)
    {
        _developerReports = developerReports;
    }
    public double CalculateTotalSalaries()
    {
        double totalSalaries = 0D ;
        foreach (var devReport in _developerReports)
        {
            totalSalaries += devReport.HourlyRate * devReport.WorkingHours;
        }
        return totalSalaries;
    }
}
```

Ahora, todo lo que tenemos que hacer es proporcionar algunos datos para esta clase y vamos a calcular nuestros costos totales:

```csharp
static void Main(string[] args)
{
    var devReports = new List<DeveloperReport>
    {
        new DeveloperReport {Id = 1, Name = "Dev1", Level = "Senior developer", HourlyRate  = 30.5, WorkingHours = 160 },
        new DeveloperReport {Id = 2, Name = "Dev2", Level = "Junior developer", HourlyRate  = 20, WorkingHours = 150 },
        new DeveloperReport {Id = 3, Name = "Dev3", Level = "Senior developer", HourlyRate  = 30.5, WorkingHours = 180 }
    };
    var calculator = new SalaryCalculator(devReports);
    Console.WriteLine($"Sum of all the developer salaries is {calculator.CalculateTotalSalaries()} dollars");
}
```

Nuestro resultado debe ser:

Primer ejemplo de Principio Abierto Cerrado

Entonces, todo esto funciona muy bien, pero ahora nuestro jefe viene a nuestra oficina y dice que necesitamos un cálculo diferente para los desarrolladores senior y junior. Los desarrolladores senior deberían tener una bonificación del 20% sobre un salario.

Por supuesto, para satisfacer este requisito, vamos a modificar nuestro método `CalculateTotalSalaries` de esta manera:

```csharp
public double CalculateTotalSalaries()
{
    double totalSalaries = 0D;
    foreach (var devReport in _developerReports)
    {
        if(devReport.Level == "Senior developer")
        {
            totalSalaries += devReport.HourlyRate * devReport.WorkingHours * 1.2;
        }
        else
        {
            totalSalaries += devReport.HourlyRate * devReport.WorkingHours;
        }
    }
    return totalSalaries;
}
```

Aunque esta solución nos va a dar el resultado correcto, no es una solución óptima.

¿Porqué es eso?

Principalmente, porque tuvimos que modificar nuestro comportamiento de clase existente que funcionó perfectamente. Otra cosa es que si nuestro jefe vuelve y nos pide que modifiquemos el cálculo para los desarrolladores junior también, tendríamos que cambiar nuestra clase nuevamente. Esto está totalmente en contra de lo que significa OCP.

Es obvio que necesitamos cambiar algo en nuestra solución, así que hagámoslo.

# Ejemplo de Calculadora de Mejor Salario - OCP implementado

Para crear un código que cumpla con el Principio Abierto Cerrado, primero vamos a crear una clase abstracta:

```csharp
public abstract class BaseSalaryCalculator
{
    protected DeveloperReport DeveloperReport { get; private set; }
    public BaseSalaryCalculator(DeveloperReport developerReport)
    {
        DeveloperReport = developerReport;
    }
    public abstract double CalculateSalary();
}
```

A continuación, vamos a crear dos clases que heredarán de la clase BaseSalaryCalculator. Como es obvio que nuestro cálculo depende del nivel del desarrollador, vamos a crear nuestras nuevas clases de esa manera:

```csharp
public class SeniorDevSalaryCalculator : BaseSalaryCalculator
{
    public SeniorDevSalaryCalculator(DeveloperReport report)
        :base(report)
    {
    }
    public override double CalculateSalary() => DeveloperReport.HourlyRate * DeveloperReport.WorkingHours * 1.2;
}
```

```csharp
public class JuniorDevSalaryCalculator : BaseSalaryCalculator
{
    public JuniorDevSalaryCalculator(DeveloperReport developerReport)
        :base(developerReport)
    {
    }
    public override double CalculateSalary() => DeveloperReport.HourlyRate * DeveloperReport.WorkingHours;
} 
```

Excelente. Ahora podemos modificar la clase `SalaryCalculator`:

```csharp
public class SalaryCalculator
{
    private readonly IEnumerable<BaseSalaryCalculator> _developerCalculation;
    public SalaryCalculator(IEnumerable<BaseSalaryCalculator> developerCalculation)
    {
        _developerCalculation = developerCalculation;
    }
    public double CalculateTotalSalaries()
    {
        double totalSalaries = 0D;
        foreach (var devCalc in _developerCalculation)
        {
            totalSalaries += devCalc.CalculateSalary();
        }
        return totalSalaries;
    }
}
```

Esto se ve mucho mejor porque no tendremos que cambiar ninguna de nuestras clases actuales si nuestro jefe viene con otra solicitud sobre el cálculo del pago interno o cualquier otra también.

Todo lo que tenemos que hacer ahora es agregar otra clase con su propia lógica de cálculo. Básicamente, nuestra clase `SalaryCalculator` ahora está cerrada para modificaciones y abierta para una extensión, que es exactamente lo que establece OCP.

Para terminar este ejemplo, modifiquemos la clase `Program.cs`:

```csharp
class Program
{
    static void Main(string[] args)
    {
        var devCalculations = new List<BaseSalaryCalculator>
        {
            new SeniorDevSalaryCalculator(new DeveloperReport {Id = 1, Name = "Dev1", Level = "Senior developer", HourlyRate = 30.5, WorkingHours = 160 }),
            new JuniorDevSalaryCalculator(new DeveloperReport {Id = 2, Name = "Dev2", Level = "Junior developer", HourlyRate = 20, WorkingHours = 150 }),
            new SeniorDevSalaryCalculator(new DeveloperReport {Id = 3, Name = "Dev3", Level = "Senior developer", HourlyRate = 30.5, WorkingHours = 180 })
        };
        var calculator = new SalaryCalculator(devCalculations);
        Console.WriteLine($"Sum of all the developer salaries is {calculator.CalculateTotalSalaries()} dollars");
    }
} 
```

Impresionante. Hemos terminado nuestro primer ejemplo.

Comencemos con otro.

# Ejemplo de filtrado de monitores de computadora

Imaginemos por un momento que tenemos la tarea de escribir una aplicación que nos brinde toda la información requerida sobre los monitores de computadora en nuestra tienda, en base a diferentes criterios. Introduciremos aquí sólo dos criterios, el tipo de monitores y el tamaño de la pantalla. Así que empecemos con eso:

```csharp
public enum MonitorType
{
    OLED,
    LCD,
    LED
}
```

```csharp
public enum Screen
{
    WideScreen,
    CurvedScreen
}
```

Para continuar, vamos a crear una clase modelo simple:

```csharp
public class ComputerMonitor
{
    public string Name { get; set; }
    public MonitorType Type { get; set; }
    public Screen Screen { get; set; }
}
```

Ahora, necesitamos implementar nuestra funcionalidad de filtrado. Por ejemplo, queremos filtrar por los tipos de monitor:

```csharp
public class MonitorFilter
{
    public List<ComputerMonitor> FilterByType(IEnumerable<ComputerMonitor> monitors, MonitorType type) =>
            monitors.Where(m => m.Type == type).ToList();
}
```

Y finalmente la clase `Program.cs`:

```csharp
class Program
{
    static void Main(string[] args)
    {
        var monitors = new List<ComputerMonitor>
        {
            new ComputerMonitor { Name = "Samsung S345", Screen = Screen.CurvedScreen, Type = MonitorType.OLED },
            new ComputerMonitor { Name = "Philips P532", Screen = Screen.WideScreen, Type = MonitorType.LCD },
            new ComputerMonitor { Name = "LG L888", Screen = Screen.WideScreen, Type = MonitorType.LED },
            new ComputerMonitor { Name = "Samsung S999", Screen = Screen.WideScreen, Type = MonitorType.OLED },
            new ComputerMonitor { Name = "Dell D2J47", Screen = Screen.CurvedScreen, Type = MonitorType.LCD }        
        };
        var filter = new MonitorFilter();
        var lcdMonitors = filter.FilterByType(monitors, MonitorType.LCD);
        Console.WriteLine("All LCD monitors");
        foreach (var monitor in lcdMonitors)
        {
            Console.WriteLine($"Name: {monitor.Name}, Type: {monitor.Type}, Screen: {monitor.Screen}");
        }
    }
 }
 ```
 
Esto va a funcionar bien. Pero, después de un par de días, recibimos una solicitud de que nuestros clientes también quieren tener la funcionalidad de filtro por pantalla.

Así que esto debería ser bastante simple, ¿no?

Vamos a cambiar la clase `MonitorFilter`:

```csharp
public class MonitorFilter
{
    public List<ComputerMonitor> FilterByType(IEnumerable<ComputerMonitor> monitors, MonitorType type) =>
        monitors.Where(m => m.Type == type).ToList();
    public List<ComputerMonitor> FilterByScreen(IEnumerable<ComputerMonitor> monitors, Screen screen) =>
        monitors.Where(m => m.Screen == screen).ToList();
}
```

Aunque esto nos va a dar el resultado correcto, tenemos un problema porque tenemos que modificar nuestra clase existente. ¿Y si recibimos otra solicitud para filtrar todos los monitores por tipo y pantalla juntos? Todos vemos a dónde nos lleva esto, hacia romper el OCP. No estamos ampliando nuestra clase `MonitorFilter` sino modificándola.

Entonces, para evitar la modificación de la clase existente, probemos otro enfoque.

Crear un par de interfaces será nuestro primer paso:

```csharp
public interface ISpecification<T>
{
    bool isSatisfied(T item);
}
```

```csharp
public interface IFilter<T>
{
    List<T> Filter(IEnumerable<T> monitors, ISpecification<T> specification);
}
```

Con la interfaz `ISpecification` podemos determinar si nuestro criterio se cumple o no y podemos enviarlo al método Filter desde la interfaz `IFilter`.

Para continuar, vamos a crear una clase separada para la especificación del tipo de monitor:

```csharp
public class MonitorTypeSpecification: ISpecification<ComputerMonitor>
{
    private readonly MonitorType _type;
    public MonitorTypeSpecification(MonitorType type)
    {
        _type = type;
    }
    public bool isSatisfied(ComputerMonitor item) => item.Type == _type;
}
```

Después de esta modificación, todo lo que tenemos que hacer es escribir una clase que implemente la interfaz `IFilter`. Pero como ya tenemos la clase `MonitorFilter`, solo vamos a modificarla:

```csharp
public class MonitorFilter : IFilter<ComputerMonitor>
{
    public List<ComputerMonitor> Filter(IEnumerable<ComputerMonitor> monitors, ISpecification<ComputerMonitor> specification) =>
        monitors.Where(m => specification.isSatisfied(m)).ToList();
}
```

Finalmente, modifiquemos la clase `Program.cs`:

```csharp
var filter = new MonitorFilter();
var lcdMonitors = filter.Filter(monitors, new MonitorTypeSpecification(MonitorType.LCD));
Console.WriteLine("All LCD monitors");
foreach (var monitor in lcdMonitors)
{
    Console.WriteLine($"Name: {monitor.Name}, Type: {monitor.Type}, Screen: {monitor.Screen}");
}
```

# Solicitudes de filtros adicionales

En este momento, somos perfectamente capaces de extender nuestra clase `MonitorFilter` sin más modificaciones. Entonces, si ahora tenemos que implementar la función de filtro por pantalla, por ejemplo, solo monitores de pantalla ancha, podemos hacerlo con una nueva clase:

```csharp
public class ScreenSpecification : ISpecification<ComputerMonitor>
{
    private readonly Screen _screen;
    public ScreenSpecification(Screen screen)
    {
        _screen = screen;
    }
    public bool isSatisfied(ComputerMonitor item) => item.Screen == _screen;
}
```

Y, podemos hacer una llamada hacia la clase `MonitorFilter`:

```csharp
Console.WriteLine("All WideScreen Monitors");
var wideScreenMonitors = filter.Filter(monitors, new ScreenSpecification(Screen.WideScreen));
foreach (var monitor in wideScreenMonitors)
{
     Console.WriteLine($"Name: {monitor.Name}, Type: {monitor.Type}, Screen: {monitor.Screen}");
}
```

Excelente.

Con esta estructura de proyecto, incluso podemos extender nuestro criterio de filtrado a, por ejemplo, solo monitores OLED y de pantalla ancha. Todo lo que tenemos que hacer es crear otra clase de especificación.

# ¿Por qué deberíamos implementar el principio abierto cerrado?

Al implementar OCP, estamos reduciendo la posibilidad de producir errores en nuestro proyecto.

Por ejemplo, si tenemos una clase completamente funcional y ya probada en producción, al extenderla en lugar de cambiarla, definitivamente tendríamos un impacto menor en el resto del sistema.

Por lo tanto, introducimos otra clase para ampliar el comportamiento de la clase principal y así evitar la modificación de la funcionalidad existente en la que pueden confiar otras clases.

Otro beneficio es que solo tenemos que probar e implementar las nuevas funciones, lo que no sería el caso si tuviéramos que cambiar la funcionalidad existente. Además, si decidimos que ya no necesitamos esta característica (en algún momento en el futuro), todo lo que tenemos que hacer es revertir solo el cambio recién implementado y eso es todo.

# Conclusión

Hemos visto cómo OCP puede ayudarnos a crear un código mejor y más fácil de mantener. Pero, como con todo lo demás, debemos ser cautelosos al implementar este principio.

A veces es simplemente imposible extender nuestra clase y todo lo que nos queda por hacer es modificar la funcionalidad existente. No debemos tener miedo de hacerlo, es bastante normal, pero al menos debemos intentar que esos cambios sean lo más discretos posible.

Por lo tanto, debemos desarrollar nuestras aplicaciones teniendo en cuenta el OCP y debemos esforzarnos por escribir código extensible tanto como podamos porque conduce a una base de código mantenible, escalable y comprobable.