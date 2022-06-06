# ¿Cómo ordenamos en LINQ?

En primer lugar, ¿a qué nos referimos con clasificar? Ordenar nos permite poder ordenar los elementos en un conjunto de datos por uno o más atributos específicos. Además, por supuesto, podemos anidar la clasificación para ordenar cada elemento del conjunto según la prioridad que deseemos.

Para nuestros ejemplos de clasificación, usaremos la lista de objetos de forma personalizados:

```csharp
var shapeList = new List<Shape>()
{
    new Shape() { ShapeId = 0, ShapeType = "Square", ShapeHeight = 2, ShapeWidth = 2,Is3D = false },
    new Shape() { ShapeId = 1, ShapeType = "Cone", ShapeHeight = 3, ShapeWidth = 1,Is3D = true },
    new Shape() { ShapeId = 2, ShapeType = "Rectangle", ShapeHeight = 4, ShapeWidth = 6,Is3D = false }
};
```

# Operadores de clasificación LINQ
Para ordenar estos datos, utilizaremos uno de los cinco operadores de ordenación de `LINQ`.

## Ordenar por

El operador `OrderBy` ordena los datos en orden ascendente (comenzando con el más pequeño y terminando con el más grande).

Comenzamos pasando una expresión lambda al método `Orderby`:

```csharp
var sortedList = shapeList.OrderBy(sl => sl.ShapeType).ToList();
```

La expresión lambda representa cada iteración a través de la colección y qué propiedad del elemento deseamos ordenar.

Tenga en cuenta que el método en sí no modifica la colección original. Además, debido a que este método es una extensión del tipo `IEnumerable`, necesitamos convertir el resultado `IEnumerable` en a Listpara obtener uno nuevo Listcon los datos ordenados como queremos.

## orden por descendiente

Para lograr lo mismo pero en orden descendente, podemos usar el método `OrderByDescending`: 

```csharp
var sortedList = shapeList.OrderByDescending(sl => sl.ShapeId).ToList();
```

Tenga en cuenta que, por ejemplo, usamos una propiedad diferente para ordenar en este momento.

Podemos inspeccionar nuestros resultados después de ordenarlos de forma `ShapeType` ascendente y `ShapeId` descendente respectivamente:

```bash
----------------------------------------
ShapeId: 1 ShapeType: Cone ShapeWidth: 1 ShapeHeight: 3 is3D: True
ShapeId: 2 ShapeType: Rectangle ShapeWidth: 6 ShapeHeight: 4 is3D: False
ShapeId: 0 ShapeType: Square ShapeWidth: 2 ShapeHeight: 2 is3D: False
----------------------------------------
----------------------------------------
ShapeId: 2 ShapeType: Rectangle ShapeWidth: 6 ShapeHeight: 4 is3D: False
ShapeId: 1 ShapeType: Cone ShapeWidth: 1 ShapeHeight: 3 is3D: True
ShapeId: 0 ShapeType: Square ShapeWidth: 2 ShapeHeight: 2 is3D: False
----------------------------------------
```

## ThenBy

Podemos usar el método `ThenBy` después del OrderBymétodo para la ordenación anidada. Después de que el OrderBymétodo haya ordenado los datos, especificamos otra propiedad para que el método `ThenBy` la use.

Como en los ejemplos anteriores, tenemos que pasar una expresión lambda a `ThenBy`: 

```csharp
var sortedList = shapeList.OrderBy(sl => sl.Is3D).ThenBy(sl => sl.ShapeId).ToList();
```

En este caso, primero queremos ordenar la lista según si las formas son 3D o no, y luego queremos ordenar por el número de identificación de las formas.

## luego por descender

Haremos lo mismo con el ThenByDescendingmétodo: 

```csharp
var sortedList = shapeList.OrderByDescending(sl => sl.Is3D).ThenByDescending(sl => sl.ShapeId).ToList();
```

Al usar el método `ThenByDescending`, clasificamos el segundo conjunto de resultados en orden descendente.

## Reverso

`Reverse` es el método de clasificación que no modifica la colección original de elementos:

```csharp
private static IEnumerable<Shape> LINQSortReverse(IEnumerable<Shape> shapeList)
{
    var reversedList = shapeList.Reverse();
    return reversedList;
}
```

Después de llamar al método `Reverse` de extensión de `LINQ` , desde la clase `Enumerable`, devolverá una lista invertida y dejará intacta la lista principal.

# ¿Cómo filtramos en LINQ?

El filtrado extrae elementos del conjunto de datos en función de los criterios que especifiquemos.

## Operadores de filtrado LINQ

LINQ realiza el filtrado con dos operadores de filtrado.

### Dónde

El método `Where` es una poderosa extensión que nos permite filtrar la colección en base a los criterios que especificamos:  

```csharp
var filteredList = shapeList.Where(sl => sl.ShapeHeight < 4).ToList();
```

En este ejemplo específico, extraemos todas las formas de la lista que son menos de cuatro.

Si necesitamos filtrar por más de un criterio, podemos utilizar los operadores lógicos `&&` o . `||` Sin embargo, si esto se vuelve demasiado detallado, podemos mover la expresión a la que pasamos Wherea un método separado para una mejor legibilidad: 

```csharp
var filteredList = shapeList.Where(sl => CheckShape(sl)).ToList();
```

Dicho esto, veamos la CheckShapeimplementación del método:

```csharp
private static bool CheckShape(Shape s)
{
    if(s.ShapeWidth < 3 && s.Is3D)
    {
        return true;
    }
    return false;
}
```

Este método debe devolver un para que la cláusula boollo maneje correctamente `Where`.

## OfType

`OfType` es un método de extensión único que verifica si el elemento actual se puede convertir a un tipo específico; de lo contrario, se elimina el elemento.

En consecuencia, esto puede ser útil para asegurarse de que todos los elementos de esta colección sean nuestro objeto personalizado `Shape`:  

```csharp
var filteredList = shapeList.OfType<Shape>().ToList();
```

La lista resultante ahora solo contendrá Shapeobjetos. Esto es extremadamente útil en situaciones en las que queremos usar una colección genérica de objetos o herencia.

## Uso de métodos de extensión

Los métodos estáticos personalizados (métodos de extensión) nos permiten personalizar o agregar funcionalidad a la forma en que ordenamos o filtramos los resultados de una consulta `LINQ`.

Vamos a crear un método de extensión para filtrar eliminando elementos nulos de una colección `List`:

```csharp
public static List<T> RemoveNullFilter<T>(this List<T> list)
{
    foreach (T item in list.ToList())
    {
        if(item == null)
        {
            list.Remove(item);
        }
    }
    return list;
}
```

El método recorre en iteración todos los elementos de la copia de la lista, eliminando los que son nulos en la original y devolviendo la lista modificada. 

Para obtener más información sobre cómo eliminar elementos de una lista en una iteración y por qué los usamos `ToList` dentro del bucle foreach.

Llamamos a esto de la misma manera que llamamos al método `Reverse`: 

```csharp
shapeList.RemoveNullFilter();
```