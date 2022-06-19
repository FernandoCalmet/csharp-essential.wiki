La idea básica detrás del Principio de inversión de dependencia es que debemos crear los módulos de nivel superior con su lógica compleja de tal manera que sean reutilizables y no se vean afectados por ningún cambio de los módulos de nivel inferior en nuestra aplicación. Para lograr este tipo de comportamiento en nuestras aplicaciones, introducimos la abstracción que desacopla los módulos de nivel superior de los de nivel inferior.

Teniendo esta idea en mente, el Principio de Inversión de Dependencia establece que

- Los módulos de alto nivel no deberían depender de los módulos de bajo nivel, ambos deberían depender de abstracciones.
- Las abstracciones no deben depender de los detalles. Los detalles deben depender de las abstracciones.

# ¿Qué son los módulos de alto y bajo nivel?

Los módulos de alto nivel describen aquellas operaciones en nuestra aplicación que tienen una naturaleza más abstracta y contienen una lógica más compleja. Estos módulos organizan módulos de bajo nivel en nuestra aplicación.

Los módulos de bajo nivel contienen componentes individuales más específicos que se centran en detalles y partes más pequeñas de la aplicación. Estos módulos se utilizan dentro de los módulos de alto nivel en nuestra aplicación.

Lo que debemos entender cuando hablamos de DIP y estos módulos es que tanto los módulos de alto nivel como los de bajo nivel dependen de abstracciones. Podemos encontrar diferentes opiniones sobre si el DIP invierte o no la dependencia entre módulos de alto y bajo nivel. Algunos están de acuerdo con la primera opinión y otros prefieren la segunda. Pero el terreno común es que el DIP crea una estructura desacoplada entre módulos de alto y bajo nivel al introducir abstracción entre ellos.

`La inyección de dependencia` es una forma de implementar el principio de inversión de dependencia.

# Ejemplo que viola DIP

Comencemos creando dos enumeraciones y una clase modelo:

```csharp
public enum Gender
{
    Male,
    Female
}
```

```csharp
public enum Position
{
    Administrator,
    Manager,
    Executive
}
```

```csharp
public class Employee
{
    public string Name { get; set; }
    public Gender Gender { get; set; }
    public Position Position { get; set; }
}
```

Para continuar, vamos a crear una clase de bajo nivel que realiza un seguimiento (de forma simplificada) de nuestros empleados:

```csharp
public class EmployeeManager
{
    private readonly List<Employee> _employees;
    public EmployeeManager()
    {
        _employees = new List<Employee>();
    }
    public void AddEmployee(Employee employee)
    {
        _employees.Add(employee);
    }
}
```

Además, vamos a crear una clase de nivel superior para realizar algún tipo de análisis estadístico de nuestros empleados:

```csharp
public class EmployeeStatistics
{
    private readonly EmployeeManager _empManager;
    public EmployeeStatistics(EmployeeManager empManager)
    {
        _empManager = empManager;
    }
    public int CountFemaleManagers()
    {
        //logic goes here
    }
}
```

Con este tipo de estructura en nuestra clase `EmployeeManager`, no podemos hacer uso de la lista `_employees` en la clase `EmployeeStatistics`, por lo que la solución obvia sería exponer esa lista privada:

```csharp
public class EmployeeManager
{
    private readonly List<Employee> _employees;
    
    public EmployeeManager()
    {
        _employees = new List<Employee>();
    }
    public void AddEmployee(Employee employee)
    {
        _employees.Add(employee);
    }
    public List<Employee> Employees => _employees;
}
```

Ahora, podemos completar la lógica del método `Count`:

```csharp
public class EmployeeStatistics 
{ 
    private readonly EmployeeManager _empManager; 
    public EmployeeStatistics(EmployeeManager empManager) 
    {
       _empManager = empManager; 
    } 
    public int CountFemaleManagers () => 
      _empManager.Employees.Count(emp => emp.Gender == Gender.Female && emp.Position == Position.Manager);
}
```

Aunque esto funcionará bien, no es lo que consideramos un buen código y viola el DIP.

¿Como es eso?

Bueno, antes que nada, nuestra clase `EmployeeStatistics` tiene una fuerte relación (acoplada) con la clase `EmployeeManager` y no podemos enviar ningún otro objeto en el constructor `EmployeeStatistics` excepto el EmployeeManagerobjeto. El segundo problema es que estamos usando la propiedad pública de la clase de bajo nivel dentro de la clase de alto nivel. Al hacerlo, nuestra clase de bajo nivel no puede cambiar su forma de realizar un seguimiento de los empleados. Si queremos cambiar su comportamiento para usar un diccionario en lugar de una lista, debemos cambiar el comportamiento `EmployeeStatistics` de la clase con seguridad. Y eso es algo que queremos evitar en la medida de lo posible.

# Mejorar nuestro código implementando el principio de inversión de dependencia

Lo que queremos es desacoplar nuestras dos clases para que ambas dependan de la abstracción.

Entonces, lo primero que debemos hacer es crear la interfaz `IEmployeeSearchable`:

```csharp
public interface IEmployeeSearchable
{
    IEnumerable<Employee> GetEmployeesByGenderAndPosition(Gender gender, Position position);
}
```

Entonces, modifiquemos la clase `EmployeeManager`:

```csharp
public class EmployeeManager: IEmployeeSearchable
{
    private readonly List<Employee> _employees;
    public EmployeeManager()
    {
        _employees = new List<Employee>();
    }
    
    public void AddEmployee(Employee employee)
    {
        _employees.Add(employee);
    }
    public IEnumerable<Employee> GetEmployeesByGenderAndPosition(Gender gender, Position position)
        => _employees.Where(emp => emp.Gender == gender && emp.Position == position);
}
```

Finalmente, podemos modificar la clase `EmployeeStatistics`:

```csharp
public class EmployeeStatistics
{
    private readonly IEmployeeSearchable _emp;
    public EmployeeStatistics(IEmployeeSearchable emp)
    {
        _emp = emp;
    }
    public int CountFemaleManagers() => 
    _emp.GetEmployeesByGenderAndPosition(Gender.Female, Position.Manager).Count();
}
```

Esto se ve mucho mejor ahora y está implementado por reglas DIP. Ahora, nuestra clase `EmployeeStatistics` no depende de la clase de nivel inferior y la clase `EmployeeManager` también puede cambiar su comportamiento con respecto al almacenamiento de empleados.

Finalmente, podemos verificar el resultado modificando la clase `Program.cs`:

```csharp
class Program
{
    static void Main(string[] args)
    {
        var empManager = new EmployeeManager();
        empManager.AddEmployee(new Employee { Name = "Leen", Gender = Gender.Female, Position = Position.Manager });
        empManager.AddEmployee(new Employee { Name = "Mike", Gender = Gender.Male, Position = Position.Administrator });
        var stats = new EmployeeStatistics(empManager);
        Console.WriteLine($"Number of female managers in our company is: {stats.CountFemaleManagers()}");
    }
}
```

# Beneficios de implementar el principio de inversión de dependencia

- Reducir el número de dependencias entre módulos es una parte importante del proceso de creación de una aplicación. Esto es algo que conseguimos si implementamos DIP correctamente. Nuestras clases no están estrechamente vinculadas con los objetos de nivel inferior y podemos reutilizar fácilmente la lógica de los módulos de nivel superior.

- Entonces, la razón principal por la que DIP es tan importante es la modularidad y la reutilización de los módulos de aplicación.

- También es importante mencionar que cambiar módulos ya implementados es arriesgado. Al depender de la abstracción y no de una implementación concreta, podemos reducir ese riesgo al no tener que cambiar módulos de alto nivel en nuestro proyecto.

- Finalmente, DIP cuando se aplica correctamente nos brinda la flexibilidad y estabilidad a nivel de toda la arquitectura de nuestra aplicación. Nuestra aplicación podrá evolucionar de forma más segura y volverse estable y robusta.

# Conclusión

Entonces, para resumir, el Principio de inversión de dependencia es la última parte de los principios SOLID que introducen una abstracción entre los componentes de alto y bajo nivel dentro de nuestro proyecto para eliminar las dependencias entre ellos.

Si alguien pregunta: "¿Debería hacer un esfuerzo para implementar el DIP en mi código?", Nuestra respuesta sería: "Sí, debería". El código débilmente acoplado y los componentes reutilizables deberían ser nuestro objetivo y nuestra responsabilidad al desarrollar aplicaciones de software.