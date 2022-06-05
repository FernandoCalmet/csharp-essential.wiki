## ¿Por qué es importante el tipo de argumento aquí?

Bueno, cuando pasamos el argumento de tipo int, double, decimal, etc. (tipos de valor básico), no pasamos el valor real sino su copia. Esto significa que nuestros valores originales no se cambian dentro de los métodos, porque pasamos una nueva copia del valor original. Como resultado, todas las operaciones dentro de un método se ejecutan sobre el valor de copia.

Podemos mostrar esto en un ejemplo:

```csharp
class Program
{
    public static void ChangeAndWrite(int number)
    {
        number = 10;
        Console.WriteLine($"Inside ChangeAndWrite method, number value is: {number}");
    }
    static void Main(string[] args)
    {
        int number = 5;
        Console.WriteLine($"Value of the number prior to ChangeAndWrite call is: {number}");

        ChangeAndWrite(number);
        Console.WriteLine($"Value of the number after the ChangeAndWrite call is: {number}");

        Console.ReadKey();
    }
}
```

Como podemos ver, el valor de la variable numérica cambia solo dentro del método `ChangeAndWrite`. Pero el valor original es el mismo que antes de llamar al método `ChangeAndWrite`. Y nuevamente, esto se debe a que estamos pasando la copia exacta del valor original.

## Uso de palabras clave de referencia y de salida

Podemos cambiar este comportamiento predeterminado. Si queremos cambiar los valores originales dentro de nuestros métodos, podemos hacerlo usando palabras clave `ref` y `out` dentro de la firma del método y tambión dentro de la llamada al método.

Podemos usar la palabra clave `ref` solo si la variable que usamos como argumento se inicializa antes de llamar a un método. Al usar la palabra clave `out`, no tenemos que inicializar una variable antes de llamar a un método, pero debemos inicializarla dentro de un método.

Entonces, simplifiquemos eso. Si queremos cambiar un valor existente de una variable dentro de un método, usaremos la palabra clave `ref`. Pero, si queremos asignar un valor completamente nuevo a la variable dentro de un método, usamos la palabra clave `out`.

## Ejemplo 1 para el tipo de valor

En el ejemplo anterior, vimos cómo se comportan las variables de tipo de valor si no usamos las palabras clave `ref` o `out`. En este, veremos el comportamiento de las variables de tipo valor cuando usamos esas palabras clave:

```csharp
class Program
{
    public static void ChangeRef(ref int numberRef)
    {
        numberRef = 25;
        Console.WriteLine($"Inside the ChangeRef method the numberRef is {numberRef}");
    }

    public static void ChangeOut(out int numberOut)
    {
        numberOut = 60;
        Console.WriteLine($"Inside the ChangeOut method the numberOut is {numberOut}");
    }
    static void Main(string[] args)
    {
        int numberRef = 15;
 
        Console.WriteLine($"Before calling the ChangeRef method the numberRef is {numberRef}");
        ChangeRef(ref numberRef);
        Console.WriteLine($"After calling the ChangeRef method the numberRef is {numberRef}");

        Console.WriteLine();

        int numberOut;
        Console.WriteLine("Before calling the ChangeOut method the numberOut is unassigned");
        ChangeOut(out numberOut);
        Console.WriteLine($"After calling the ChangeOut method the numberOut is {numberOut}");

        Console.ReadKey();
    }
}
```

Todo esto está bastante claro. Si usamos `ref` la palabra clave `out` o en la variable de tipo de valor, su valor original cambiará. Pero la diferencia es que con la palabra clave `out` podemos usar variables no asignadas.

## Ejemplo 2 para el tipo de referencia

Hemos aprendido que el tipo de referencia no almacena su valor dentro de su propia ubicación de memoria. Almacena la dirección hacia la ubicación de la memoria donde se almacena el valor. Por lo tanto, cuando enviamos un argumento como tipo de referencia al método y cambiamos ese parámetro, se cambia el valor original. Esto se debe a que no estamos enviando la copia del valor sino la copia de la dirección que apunta al valor original. Esto es lo mismo que cuando usamos la palabra clave ref con los tipos de valor.

Aún así, podemos usar la palabra clave ref con los tipos de referencia si queremos crear un nuevo objeto con la misma dirección.

Veamos todo esto en un ejemplo:

```csharp
class Program
{
    public static void ChangeColor(Pen pen)
    {
        pen.Color = Color.Green;
        Console.WriteLine($"Inside the ChangeColor method the color is {pen.Color}");
    }

    public static void CreateNewObjectWithoutRef(Pen pen)
    {
        pen = new Pen(Color.Red);
        Console.WriteLine($"Inside the CreateNewObjectWithoutRef method the color of new pen object is {pen.Color}");
    }

    public static void CreateNewObjectWithRef(ref Pen pen)
    {
        pen = new Pen(Color.Yellow);
        Console.WriteLine($"Inside the CreateNewObjectWithRef method the color of new pen object is {pen.Color}");
    }

    static void Main(string[] args)
    {
        Pen pen = new Pen(Color.Blue);

        Console.WriteLine($"Before ChangeColor method: {pen.Color}");
        ChangeColor(pen);
        Console.WriteLine($"After the ChangeColor method: {pen.Color}");

        Console.WriteLine();

        Console.WriteLine($"Before CreateNewObjectWithoutRef method: {pen.Color}");
        CreateNewObjectWithoutRef(pen);
        Console.WriteLine($"After CreateNewObjectWithoutRef method: {pen.Color}");

        Console.WriteLine();

        Console.WriteLine($"Before CreateNewObjectWithRef method: {pen.Color}");
        CreateNewObjectWithRef(ref pen);
        Console.WriteLine($"After CreateNewObjectWithRef method: {pen.Color}");

        Console.ReadKey();
    }
}
```

En el primer método, no usamos la palabra clave ref. El valor se cambia porque pasamos la copia de la dirección en la que se almacena el valor original. En el segundo método, el valor original permanece igual. Eso es porque creamos un nuevo objeto dentro del método, por lo que se asigna la nueva dirección de memoria. Pero en el tercer método, usamos la palabra clave `ref` y el valor original cambia. ¿Por qué? Porque con la palabra clave `ref` estamos copiando la misma dirección a un nuevo objeto.