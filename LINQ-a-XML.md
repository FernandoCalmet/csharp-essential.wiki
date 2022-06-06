# Uso de LINQ a XML

Comencemos por crear un documento XML que usaremos para el primer grupo de ejemplos. Contiene información sobre tres estudiantes y los cursos que han tomado:

```xml
<Students>
 <Student ID="111">
   <FirstName>John</FirstName>
   <LastName>Doe</LastName>
   <DateOfBirth>2000-10-2</DateOfBirth>
   <Semester>2</Semester>
   <Major>Computer Science</Major>
   <Courses>
     <Course ID="CS103">
       <Grade>7.3</Grade>
     </Course>
     <Course ID="CS202">
       <Grade>6.9</Grade>
     </Course>
   </Courses>
 </Student>
 <Student ID="222">
   <FirstName>Jane</FirstName>
   <LastName>Doe</LastName>
   <DateOfBirth>2001-2-22</DateOfBirth>
   <Semester>1</Semester>
   <Major>Electrical Engineering</Major>
   <Courses>
     <Course ID="EE111">
       <Grade>5.6</Grade>
     </Course>
     <Course ID="EE303">
       <Grade>8.8</Grade>
     </Course>
   </Courses>
 </Student>
 <Student ID="333">
   <FirstName>Jim</FirstName>
   <LastName>Doe</LastName>
   <DateOfBirth>2000-3-12</DateOfBirth>
   <Semester>2</Semester>
   <Major>Computer Science</Major>
   <Courses>
     <Course ID="CS103">
       <Grade>7.6</Grade>
     </Course>
     <Course ID="CS202">
       <Grade>8.2</Grade>
     </Course>
   </Courses>
 </Student>
</Students>
```

LINQ to XML admite dos tipos de formas de sintaxis:

- Sintaxis de consulta
- Sintaxis del método

Veamos una consulta simple que usa el formulario de sintaxis de consulta:

```csharp
var studentsXML = XElement.Load("Students.xml");
var students = 
    from student in studentsXML.Elements("Student")
    select student.Element("FirstName").Value + " " + student.Element("LastName").Value;
foreach(var student in students)
{
    Console.WriteLine(student);
}
```

Primero, cargamos el XML desde un archivo usando el XElement.Load()método. Luego, seleccionamos a todos los alumnos y devolvemos la concatenación de su nombre y apellido.

Veamos la misma consulta en forma de sintaxis de método:

```csharp
var studentsXML = XElement.Load("Students.xml"); 
var students = studentsXML.Elements("Student") 
    .Select(student => student.Element("FirstName").Value + " " + student.Element("LastName").Value); 
foreach(var student in students) 
{ 
    Console.WriteLine(student); 
}
```

En el futuro, usaremos la forma de sintaxis del método la mayor parte del tiempo. Sin embargo, vamos a mostrar ambas formas en algunos casos interesantes.

# Clases principales de LINQ to XML

En los ejemplos introductorios, usamos class `XElement` para cargar el documento XML en la memoria.

`XElement` es una de las clases más importantes en LINQ to XML y representa un elemento XML. Además de consultar un árbol XML, también podemos usar `XElement` para crear un nuevo árbol XML o modificar uno existente.

Otras clases importantes son `XAttribute` y `XDocument`. `XAttribute` representa un atributo XML, mientras que `XDocument` representa todo el documento XML (junto con la declaración XML, las instrucciones de procesamiento y los comentarios). Podemos optar por usar `XDocument` en lugar de `XElement`, solo si necesitamos esta funcionalidad adicional, de lo contrario, `XElement` es mucho más simple de usar.

# Crear árbol XML

Primero, veamos cómo crear un nuevo árbol XML usando LINQ to XML:

```csharp
XElement students =
    new XElement("Students",
        new XElement("Student",
            new XAttribute("ID", "111"),
            new XElement("FirstName", "John"),
            new XElement("LastName", "Doe"),
            new XElement("DateOfBirth", "2000-10-2"),
            new XElement("Semester", "2"),
            new XElement("Major", "Computer Science"),
            new XElement("Courses",
                new XElement("Course",
                    new XAttribute("ID", "CS103"),
                    new XElement("Grade", "7.3")
                ),
                new XElement("Course",
                    new XAttribute("ID", "CS202"),
                    new XElement("Grade", "6.9")
                )
            )
        )
    );
```
Aquí, usamos objetos anidados `XElement`(y `XAttribute`) para crear el árbol XML. Podemos ver que uno o más elementos secundarios se pueden pasar como parámetros al constructor del elemento principal.

Por supuesto, otra forma de crear un árbol XML es usar una consulta LINQ to XML, como ya hemos visto en nuestros ejemplos.

# Consultas con LINQ to XML

Ahora, aprendamos a realizar consultas más complejas con LINQ to XML. Hay varias formas de buscar elementos específicos en un árbol XML.

Podemos filtrar por:

- Valor del elemento
- Valor de atributo
- Elementos y/o atributos en elementos anidados

## Consulta por valor de elemento

Podemos usar el valor de un elemento XML para filtrar un árbol XML:

```csharp
var students = StudentsXML.Elements("Student")
    .Where(student => ((DateTime)student.Element("DateOfBirth")).Year == 2000)
    .Select(student => (string)student.Element("FirstName") 
        + " " + (string)student.Element("LastName") 
        + " (" + ((DateTime)student.Element("DateOfBirth")).ToShortDateString() + ")");
```

Obtenemos los estudiantes que nacieron en el año 2000. El Enumerable devuelto contiene cadenas con el nombre, el apellido y la fecha de nacimiento de los estudiantes seleccionados.

## Consulta por valor de atributo

También podemos filtrar un árbol XML usando el valor del atributo de un elemento XML:

```csharp
var student = StudentsXML.Elements("Student")
    .Where(student => (int)student.Attribute("ID") == 222)
    .FirstOrDefault();
```

La consulta devuelve el objeto estudiante con un ID igual a 222.

## Consulta en elementos anidados

En este caso, podemos filtrar un árbol XML basado en elementos anidados con características específicas:

```csharp
var students = StudentsXML.Elements("Student")
    .Where(student => student.Elements("Courses").Elements("Course")
        .Any(course => (string)course.Attribute("ID") == "CS103"));
```

Aquí, consultamos a todos los estudiantes que han tomado el curso con una ID igual a CS103. En general, podemos utilizar cualquier combinación de elementos y atributos en nuestras consultas para obtener los resultados deseados.

# Actualizaciones con LINQ to XML

También podemos usar LINQ to XML para modificar un árbol XML de varias maneras.

Más específicamente, podemos:

- Insertar un nuevo elemento/atributo
- Actualizar un elemento/atributo existente
- Eliminar un elemento/atributo existente 

## Insertar un nuevo elemento/atributo

Podemos modificar un árbol XML existente insertando uno o más elementos o atributos:

```csharp
var students = StudentsXML.Elements("Student")
    .Where(student => (int)student.Element("Semester") == 2
        && (string)student.Element("Major") == "Computer Science");
foreach (var student in students)
{
    student.Element("Courses").Add(new XElement("Course", new XAttribute("ID", "CS204"), new XElement("Grade")));
}
studentsXML.Save("student_out.xml");
```

Podemos ver que hemos agregado un nuevo curso (CS204) a todos los estudiantes del 2do semestre. Tenga en cuenta que hemos optado por dejar vacío el elemento Grado. Además, podemos combinar dos condiciones con el operador "AND" (&&) en la cláusula `Where()`.

Además, podemos guardar el árbol XML actualizado en un nuevo archivo utilizando el método `XElement.Save()`.

## Actualizar un elemento/atributo existente

Al actualizar uno o más elementos y/o atributos, podemos cambiar un árbol XML:

```csharp
var student = StudentsXML.Elements("Student")
    .Where(student => (int)student.Attribute("ID") == 333)
    .FirstOrDefault();
student.Element("FirstName").Value = "Jimmy";
```

Aquí, cambiamos el nombre del estudiante con ID igual a 333.

## Eliminar un elemento/atributo existente

Finalmente, podemos eliminar uno o más elementos y atributos:

```csharp
StudentsXML.Elements("Student")
    .Where(student => (int)student.Attribute("ID") == 333)
    .Remove();
```

Aquí, eliminamos al estudiante con una identificación igual a 333.

# Consultas avanzadas con LINQ to XML

Hasta ahora, hemos visto consultas simples que operan en un único árbol XML. Sin embargo, hay casos en los que necesitamos unir dos o más árboles XML para obtener resultados más complejos. Además, podemos agrupar los resultados u ordenarlos según el valor de un elemento o atributo específico.

Para los ejemplos de consultas avanzadas vamos a utilizar el siguiente XML:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<University>
  <Students>
    <Student ID="111">
      <FirstName>John</FirstName>
      <LastName>Doe</LastName>
      <DateOfBirth>2000-10-2</DateOfBirth>
      <Semester>1</Semester>
      <Major>Computer Science</Major>
      <Courses>
        <Course ID="CS101">
          <Grade>7.3</Grade>
        </Course>
        <Course ID="CS102">
          <Grade>6.9</Grade>
        </Course>
      </Courses>
    </Student>
    <Student ID="222">
      <FirstName>Jane</FirstName>
      <LastName>Doe</LastName>
      <DateOfBirth>2001-2-22</DateOfBirth>
      <Semester>1</Semester>
      <Major>Electrical Engineering</Major>
      <Courses>
        <Course ID="EE101">
          <Grade>5.6</Grade>
        </Course>
        <Course ID="EE102">
          <Grade>8.8</Grade>
        </Course>
      </Courses>
    </Student>
    <Student ID="333">
      <FirstName>Jim</FirstName>
      <LastName>Doe</LastName>
      <DateOfBirth>2000-3-12</DateOfBirth>
      <Semester>2</Semester>
      <Major>Computer Science</Major>
      <Courses>
        <Course ID="CS102">
          <Grade>7.6</Grade>
        </Course>
        <Course ID="CS103">
          <Grade>8.2</Grade>
        </Course>
      </Courses>
    </Student>
  </Students>
  <Courses>
    <Course ID="CS101">
      <Title>Intro to programming</Title>
      <Credits>5</Credits>
    </Course>  
    <Course ID="CS102">
      <Title>Discrete Mathematics</Title>
      <Credits>4</Credits>
    </Course>  
    <Course ID="CS103">
      <Title>Data structures</Title>
      <Credits>6</Credits>
    </Course>  
    <Course ID="EE101">
      <Title>Electric fields</Title>
      <Credits>5</Credits>
    </Course>  
    <Course ID="EE102">
      <Title>Electronics</Title>
      <Credits>6</Credits>
    </Course>  
  </Courses>
</University>
```

Hemos creado un elemento raíz con el nombre `University`. El elemento raíz contiene dos secuencias, una con estudiantes y otra con cursos. Los elementos `Courses` brindan información sobre el título del curso y los créditos que ofrece cada curso.

## Unir dos árboles XML (y crear objetos anónimos)

Veamos una consulta que une las dos secuencias:

```csharp
var students = UniversityXML.Elements("Students").Elements("Student")
    .Where(student => (string)student.Attribute("ID") == "111")
    .Select(student => new
    {
        Name = (string)student.Element("FirstName") + " " + (string)student.Element("LastName"),
        Courses = student.Elements("Courses").Elements("Course")
            .Join(UniversityXML.Elements("Courses").Elements("Course"),
                studentCourse => (string)studentCourse.Attribute("ID"),
                course => (string)course.Attribute("ID"),
                (studentCourse, course) => new
                {
                    Id = (string)course.Attribute("ID"),
                    Title = (string)course.Element("Title"),
                    Grade = (decimal)studentCourse.Element("Grade"),
                    Credits = (int)course.Element("Credits")
                })
    });
```

Esta consulta primero selecciona al estudiante con una ID igual a 111. Luego, crea un nuevo objeto anónimo que consta de dos propiedades: `Name` y `Courses`. La propiedad `Courses` es una lista que también contiene objetos anónimos.

Esos objetos corresponden a los cursos tomados por el estudiante y combinan información de las dos listas:

- `Id`, `Title`, y `Credits` se toman de los elementos `Classes` y,
- `Grade` proviene del elemento `Student`.

Veamos esta operación de combinación con el formulario de sintaxis de consulta:

```csharp
var students = 
    from student in UniversityXML.Elements("Students").Elements("Student")
    where (string)student.Attribute("ID") == "111"
    select new
    {
        Name = (string)student.Element("FirstName") + " " + (string)student.Element("LastName"),
        Courses =
        (
            from studentCourses in student.Elements("Courses").Elements("Course")
            join course in UniversityXML.Elements("Courses").Elements("Course")
            on (string)(studentCourses.Attribute("ID")) equals (string)course.Attribute("ID")
            select new
            {
                Id = (string)course.Attribute("ID"),
                Title = (string)course.Element("Title"),
                Grade = (decimal)studentCourses.Element("Grade"),
                Credits = (int)course.Element("Credits")
             }
         )
     };
```

## Unir dos árboles XML (y crear objetos de clase con nombre)

Aquí, modificaremos el ejemplo anterior, para que produzca un objeto (o una lista de objetos) basado en una clase `Student` (no objetos anónimos):

```csharp
var students = UniversityXML.Elements("Students").Elements("Student")
    .Where(student => (string)student.Attribute("ID") == "111")
    .Select(student => new Student()
    {
        Name = (string)student.Element("FirstName") + " " + (string)student.Element("LastName"),
        Courses = student.Elements("Courses").Elements("Course")
            .Join(UniversityXML.Elements("Courses").Elements("Course"),
                studentCourse => (string)studentCourse.Attribute("ID"),
                course => (string)course.Attribute("ID"),
                (studentCourse, course) => new Course()
                {
                    Id = (string)course.Attribute("ID"),
                    Title = (string)course.Element("Title"),
                    Grade = (decimal)studentCourse.Element("Grade"),
                    Credits = (int)course.Element("Credits")
                })
    });
```

## Unir dos árboles XML (y crear un nuevo XElement)

En lugar de crear objetos C# (anónimos o no), podemos crear un nuevo `XElement`:

```csharp
var newElement = 
    new XElement("Students",
        UniversityXML.Elements("Students").Elements("Student")
            .Where(student => (string)student.Attribute("ID") == "111")
            .Select(student => new XElement("Student",
                new XElement("Name", (string)student.Element("FirstName") + " " + (string)student.Element("LastName")),
                new XElement("Courses", student.Elements("Courses").Elements("Course")
                    .Join(UniversityXML.Elements("Courses").Elements("Course"),
                        studentCourse => (string)studentCourse.Attribute("ID"),
                        course => (string)course.Attribute("ID"),
                        (studentCourse, course) => new XElement("Course",
                            new XAttribute("Id", (string)course.Attribute("ID")),
                            new XElement("Title", (string)course.Element("Title")),
                            new XElement("Grade", (decimal)studentCourse.Element("Grade")),
                            new XElement("Credits", (int)course.Element("Credits"))
                        )
                    )
                )
            ))
        );
```

El resultado de esta consulta es un nuevo `XElement` que contiene la información combinada de la combinación:

```xml
<Students>
  <Student>
    <Name>John Doe</Name>
    <Courses>
      <Course ID="CS101">
        <Title>Intro to programming</Title>
        <Grade>7.3</Grade>
        <Credits>5</Credits>
      </Course>
      <Course ID="CS102">
        <Title>Discrete Mathematics</Title>
        <Grade>6.9</Grade>
        <Credits>4</Credits>
      </Course>
    </Courses>
  </Student>
</Students>
```

## Funciones agregadas

Veamos cómo podemos usar las funciones agregadas de LINQ para calcular sumas y conteos:

```csharp
var students = UniversityXML.Elements("Students").Elements("Student")
    .Select(student => new
    {
        Name = (string)student.Element("FirstName") + " " + (string)student.Element("LastName"),
        TotalCredits = student.Elements("Courses").Elements("Course")
            .Join(UniversityXML.Elements("Courses").Elements("Course"),
                studentCourse => (string)studentCourse.Attribute("ID"),
                course => (string)course.Attribute("ID"),
                (studentCourse, course) => (int)course.Element("Credits")
            )
            .Sum(),
        CoursesCount = student.Elements("Courses").Elements("Course")
            .Join(UniversityXML.Elements("Courses").Elements("Course"),
                studentCourse => (string)studentCourse.Attribute("ID"),
                course => (string)course.Attribute("ID"),
                (studentCourse, course) => (string)course.Attribute("ID")
            )
            .Count()
    });
```

Esta consulta devuelve la suma de créditos que ha obtenido cada estudiante. También devuelve un recuento de los cursos que ha seguido.

## Agrupación de resultados

Al aplicar el método `GroupBy()` a nuestra consulta, podemos agrupar los resultados en función de un elemento o atributo específico:

```csharp
var students = 
    new XElement("Semesters",
        UniversityXML.Elements("Students").Elements("Student")
            .GroupBy(student => (int)student.Element("Semester"))
            .Select(group => new XElement("Semester",
                new XAttribute("ID", (int)group.Key),
                group.Select(s =>
                    new XElement("Student",
                        new XElement("FirstName", (string)s.Element("FirstName")),
                        new XElement("LastName", (string)s.Element("LastName"))
                    )
                )
            )));
```

Aquí, agrupamos por el elemento `Semester` y obtenemos secuencias de estudiantes según su semestre:

```xml
<Semesters>
  <Semester ID="1">
    <Student>
      <FirstName>John</FirstName>
      <LastName>Doe</LastName>
    </Student>
    <Student>
      <FirstName>Jane</FirstName>
      <LastName>Doe</LastName>
    </Student>
  </Semester>
  <Semester ID="2">
    <Student>
      <FirstName>Jim</FirstName>
      <LastName>Doe</LastName>
    </Student>
  </Semester>
</Semesters>
```

## Uso de espacios de nombres en LINQ to XML

Hasta ahora, hemos tratado con documentos XML que no contenían ningún espacio de nombres. Podemos crear un nuevo árbol XML con un espacio de nombres predeterminado como este:

```csharp
XNamespace st = "http://www.testuni.edu/def";
XElement students =
    new XElement(st + "Students",
        new XElement(st + "Student",
            new XAttribute("ID", "111"),
            new XElement(st + "FirstName", "John"),
            new XElement(st + "LastName", "Doe"),
            new XElement(st + "DateOfBirth", "2000-10-2"),
            new XElement(st + "Semester", "2"),
            new XElement(st + "Major", "Computer Science"),
            new XElement(st + "Courses",
                new XElement(st + "Course",
                    new XAttribute("ID", "CS103"),
                    new XElement(st + "Grade", "7.3")
                ),
                new XElement(st + "Course",
                    new XAttribute("ID", "CS202"),
                    new XElement(st + "Grade", "6.9")
                )
            )
        )
    );
```

Después de crear un nuevo objeto `XNamespace`, debemos agregarlo a cada elemento en el árbol XML para obtener el resultado:

```xml
<Students xmlns="http://www.testuni.edu/def">
  <Student ID="111">
    <FirstName>John</FirstName>
    <LastName>Doe</LastName>
    <DateOfBirth>2000-10-2</DateOfBirth>
    <Semester>2</Semester>
    <Major>Computer Science</Major>
    <Courses>
      <Course ID="CS103">
        <Grade>7.3</Grade>
      </Course>
      <Course ID="CS202">
        <Grade>6.9</Grade>
      </Course>
    </Courses>
  </Student>
</Students>
```

También podemos proporcionar un prefijo de espacio de nombres, en lugar de tener un espacio de nombres predeterminado:

```csharp
XNamespace st = "http://www.testuni.edu/def";
XElement students =
    new XElement(st + "Students",
        new XAttribute(XNamespace.Xmlns + "st", "http://www.testuni.edu/def"),
        new XElement(st + "Student",
            new XAttribute("ID", "111"),
            new XElement(st + "FirstName", "John"),
            new XElement(st + "LastName", "Doe"),
            new XElement(st + "DateOfBirth", "2000-10-2"),
            new XElement(st + "Semester", "2"),
            new XElement(st + "Major", "Computer Science"),
            new XElement(st + "Courses",
                new XElement(st + "Course",
                    new XAttribute("ID", "CS103"),
                    new XElement(st + "Grade", "7.3")
                ),
                new XElement(st + "Course",
                    new XAttribute("ID", "CS202"),
                    new XElement(st + "Grade", "6.9")
                )
            )
        )
    );
```

La diferencia aquí es que agregamos un objeto `XAttribute` (con el prefijo 'st:') al elemento Estudiantes:

```xml
<st:Students xmlns:st="http://www.testuni.edu/def">
  <st:Student ID="111">
    <st:FirstName>John</st:FirstName>
    <st:LastName>Doe</st:LastName>
    <st:DateOfBirth>2000-10-2</st:DateOfBirth>
    <st:Semester>2</st:Semester>
    <st:Major>Computer Science</st:Major>
    <st:Courses>
      <st:Course ID="CS103">
        <st:Grade>7.3</st:Grade>
      </st:Course>
      <st:Course ID="CS202">
        <st:Grade>6.9</st:Grade>
      </st:Course>
    </st:Courses>
  </st:Student>
</st:Students>
```csharp

Por supuesto, podemos hacer varias cosas con espacios de nombres XML. Por ejemplo, podemos tener más de un espacio de nombres con sus respectivos prefijos. O bien, podemos usar el espacio de nombres predeterminado, además de uno o más prefijos de espacios de nombres.