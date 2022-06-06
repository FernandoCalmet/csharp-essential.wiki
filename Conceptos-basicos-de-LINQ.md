# ¿Qué es LINQ?

LINQ es un lenguaje de consulta uniforme, introducido con .NET 3.5 que podemos usar para recuperar datos de diferentes fuentes de datos. Estas fuentes de datos incluyen la colección de objetos, bases de datos relacionales, conjuntos de datos ADO.NET, archivos XML, etc.

# Diferentes pasos de una operación de consulta LINQ

Exploremos los tres pasos distintos de una operación de consulta LINQ:

- Obtener la fuente de datos
- Crear la consulta
- Ejecutar la consulta

## Obtener la fuente de datos

Una fuente de datos LINQ válida debe admitir la interfaz `IEnumerable<T>` o una interfaz que herede de ella.

Entonces, definamos una fuente de datos simple:

```csharp
var studentIds = new int[10] { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
```

El `studentIds` es una matriz y es compatible con la interfaz `IEnumerable<T>`. 

Los tipos que admiten una interfaz derivada `IEnumerable<T>` (`IQueryable<T>`) se denominan tipos consultables . Un tipo consultable se puede aplicar directamente como fuente de datos `LINQ`. Sin embargo, si la fuente de datos no está representada en la memoria como un tipo consultable, tenemos que usar `LINQ` proveedores para cargarla en un formulario consultable.

## Crear la consulta

Una consulta especifica qué información queremos recuperar de la fuente de datos. 

Para crear una consulta, tenemos que importar `LINQ` a nuestro código:

```csharp
using System.Linq;
```

Ahora definamos la consulta:

```csharp
var studentsWithEvenIds =
    from studentId in studentIds
    where (studentId % 2) == 0
    select studentId;
```

Aquí, estamos devolviendo la colección `IEnumerable<int>` llamada `studentsWithEvenIds`. Contiene todas las identificaciones de estudiantes con números pares.

La expresión de consulta tiene tres cláusulas. El `from`, `where` y `select`. La cláusula `from` describe la fuente de datos. La cláusula `where` aplica filtros y `select` produce el resultado de la consulta dando forma a los datos.

Tenemos que prestar atención a un hecho importante: aún no estamos ejecutando la consulta.

## Ejecutar la consulta

Hay dos formas de ejecutar una consulta LINQ:

- Ejecución Diferida
- Ejecución Inmediata

## Ejecución Diferida

Diferimos la ejecución real de nuestra consulta anterior hasta que iteramos sobre ella usando una declaración `foreach`. Este concepto se llama ejecución diferida o carga diferida :

```csharp
foreach (int studentId in studentsWithEvenIds)
{
    Console.Write("Student Id {0} which is even.", studentId);
}
```

## Ejecución Inmediata

La ejecución inmediata es completamente lo contrario de la ejecución diferida. Aquí, ejecutamos nuestra consulta y obtenemos el resultado inmediatamente. Funciones agregadas como `Count`, `Average`, `Min`, y operadores `Max` de `Sum`,elementos como `First`, `Last`, `SingleToList`, `ToArray`, `ToDictionary` son algunos ejemplos.

Veremos estas funciones en acción en el resto del artículo.

## Formas básicas de escribir consultas LINQ

Hay dos formas básicas de escribir consultas LINQ:

- Sintaxis de consulta
- Sintaxis del método

### Sintaxis de consulta

Para comenzar con nuestro ejemplo, vamos a definir un método que devuelva nuestra fuente de datos:

```csharp
static IQueryable<Student> GetStudentsFromDb()
{
    return new[] {  
        new Student() { StudentID = 1, StudentName = "John Nigel", Mark = 73, City ="NYC"} ,
        new Student() { StudentID = 2, StudentName = "Alex Roma",  Mark = 51 , City ="CA"} ,
        new Student() { StudentID = 3, StudentName = "Noha Shamil",  Mark = 88 , City ="CA"} ,
        new Student() { StudentID = 4, StudentName = "James Palatte" , Mark = 60, City ="NYC"} ,
        new Student() { StudentID = 5, StudentName = "Ron Jenova" , Mark = 85 , City ="NYC"} 
    }.AsQueryable();
}
```

Vamos a usar una sintaxis de consulta `LINQ` para encontrar a todos los estudiantes con `Mark` más de 80:

```csharp
var studentList = GetStudentsFromDb();
var highPerformingStudents = from student in studentList
    where student.Mark > 80
    select student;
```

La sintaxis de consulta comienza con una cláusula `from`. A partir de entonces, podemos usar cualquier operador de consulta estándar para unir, agrupar o filtrar el resultado. En este ejemplo, lo usamos wherecomo el operador de consulta estándar. La sintaxis de consulta termina con a selectuna cláusula `groupBy` o.

### Sintaxis del método

La sintaxis de métodos utiliza métodos de extensión proporcionados en las clases `Enumerable` y `Queryable`.

Para ver esa sintaxis en acción, creemos otra consulta:

```csharp
var highPerformingStudents = studentList.Where(s => s.Mark > 80);
```

En este ejemplo, usamos el Where()método de extensión y proporcionamos una expresión lambda `s => s.Mark > 80` como argumento.

# Expresiones lambda con LINQ

En `LINQ`, usamos expresiones lambda de manera conveniente para definir funciones anónimas. Es posible pasar una expresión lambda como variable o como parámetro a una llamada de método. Sin embargo, en muchos métodos `LINQ`, las expresiones lambda se usan como parámetro. Como resultado, hace que la sintaxis sea breve y precisa. Su alcance se limita a donde se utiliza como expresión. Por lo tanto, no podemos reutilizarlo después.

Para ver la expresión Lambda en juego, creemos una consulta:

```csharp
var firstStudent = studentList.Select(x => x.StudentName);
```

La expresión `x => x.StudentName` es una expresión lambda.  xaquí hay un parámetro de entrada para la función anónima que representa cada objeto dentro de la colección.

# Métodos LINQ de uso frecuente 

Como ya hemos visto el Wheremétodo en acción, echemos un vistazo a los otros métodos principales de LINQ que usamos en nuestra programación diaria de C#. 

## Clasificación: OrderBy, OrderByDecending

Podemos usar el método `OrderBy()` para ordenar una colección en orden ascendente según la propiedad seleccionada:

```csharp
var selectStudentsWithOrderById = studentList.OrderBy(x => x.StudentID);
```

Similar al método `OrderBy()`, el método `OrderByDescending()` ordena la colección usando la propiedad `StudentID` en orden descendente:

```csharp
var selectStudentsWithOrderByDescendingId = studentList.OrderByDescending(x => x.StudentID);
```

## Proyección: Seleccionar

Usamos el Selectmétodo para proyectar cada elemento de una secuencia en una nueva forma:

```csharp
var studentsIdentified = studentList.Where(c => c.StudentName == name)
    .Select(stu => new Student {StudentName = stu.StudentName , Mark = stu.Mark});
```

Aquí, filtramos solo a los estudiantes con el nombre requerido y luego usamos el Selectmétodo de proyección para devolver estudiantes con solo StudentNamey Markpropiedades pobladas. De esta manera, podemos extraer fácilmente solo la información requerida de nuestros objetos.

## Agrupación: GroupBy

Podemos usar el método `GroupBy()` para agrupar elementos en función de la función de selector de clave especificada. En este ejemplo, estamos usando `City`:

```csharp
var studentListGroupByCity = studentList.GroupBy(x => x.City);
```

Una cosa para mencionar. Todos los métodos anteriores (`where`, `orderby`, `orderbydescending`, `select`, `groupby`) devuelven la colección como resultado. Entonces, para usar todos los datos dentro de la colección, tenemos que iterar sobre ellos.

## All, Any, Contains

Podemos usar `All()` para determinar si todos los elementos de una secuencia satisfacen una condición:

```csharp
var hasAllStudentsPassed = studentList.All(x => x.Mark > 50);
```

De manera similar, podemos usar `Any()` para determinar si algún elemento de una secuencia existe o cumple una condición:

```csharp
var hasAnyStudentGotDistinction = studentList.Any(x => x.Mark > 86);
```

El método `Contains()` determina si una secuencia o una colección contiene un elemento específico:

```csharp
var studentContainsId = studentList.Contains(new Student { StudentName = "Noha Shamil"}, new StudentNameComparer());
```

## Particionamiento: Skip, Take

`Skip()` omitirá un número específico de elementos en una secuencia y devolverá los elementos restantes:

```csharp
var skipStuentsUptoIndexTwo = studentList.Skip(2);
```

`Take()` devolverá un número específico de elementos desde el primer elemento en una secuencia:

```csharp
var takeStudentsUptoIndexTwo = studentList.Take(2);
```

## Agregación: Count, Máx., Mín., Sum, Avarage

La aplicación del método `Sum()` en la propiedad Markdará la suma de todas las marcas:

```csharp
var sumOfMarks = studentList.Sum(x => x.Mark);
```

Podemos utilizar el método `Count()` para devolver el número de alumnos con una puntuación superior a 65: 

```csharp
var countOfStudents = studentList.Count(x => x.Mark > 65);
```

`Max()` mostrará la Markpuntuación más alta de un estudiante de la colección:

```csharp
var maxMarks = studentList.Max(x => x.Mark);
```

`Min()` mostrará las calificaciones más bajas obtenidas por un estudiante de la colección:

```csharp
var minMarks = studentList.Min(x => x.Mark);
```

Podemos usar `Average()` para calcular el promedio de una secuencia de valores numéricos:

```csharp
var avgMarks = studentList.Average(x => x.Mark);
```

## Elementos: First, FirstOrDefault, Single, SingleOrDefault

`First()` devuelve el primer elemento de la lista que cumple la función `predicate`. Sin embargo, si la secuencia de entrada es nula, arroja `ArgumentNullException` y si no hay ningún elemento para una condición, arroja `InvalidOperationException`:

```csharp
var firstStudent = studentList.First(x => x.StudentID % 2 == 0);
```

`FirstOrDefault()` funciona de manera similar al método `First()` para casos de uso positivos. Si no se encuentra ningún elemento, devolverá nulos los tipos de referencia y un valor predeterminado para los tipos de valor:

```csharp
var firstOrDefaultStudent = studentList.FirstOrDefault(x => x.StudentID == 1);
```

El método `Single()` devuelve solo un elemento de la colección después de cumplir la condición. También lanza las mismas excepciones que el método `First()` si la fuente o el predicado es nulo, o si más de un elemento satisface la condición del predicado:

```csharp
var singleStudent = studentList.Single(x => x.StudentID == 1);
```

El método `SingleOrDefault()` funciona de manera similar a `Single()` cuando encontramos el elemento requerido. Pero si no podemos encontrar un elemento que cumpla con nuestra condición, el método devolverá null el tipo de referencia o el valor predeterminado para los tipos de valor:

```csharp
var singleOrDefaultStudent = studentList.SingleOrDefault(x => x.StudentID  == 1);
```

# Ventajas y desventajas de usar LINQ

Veamos algunas ventajas de usar LINQ:

- Mejora la legibilidad del código.
- Proporciona verificación de tipos de objetos en tiempo de compilación
- Proporciona compatibilidad con `IntelliSense` para la recopilación genérica
- Las consultas LINQ se pueden reutilizar
- Proporciona métodos integrados para escribir menos código y acelerar el desarrollo
- Proporciona una sintaxis de consulta común para varias fuentes de datos

También hay desventajas de usar LINQ:

- Difícil escribir consultas complejas como SQL
- Degradación del rendimiento si las consultas no se escriben con precisión
- Requerir volver a compilar y volver a implementar cada vez que se realiza un cambio en la consulta
- No aprovecha al máximo las características de SQL, como el plan de ejecución en caché para el procedimiento almacenado