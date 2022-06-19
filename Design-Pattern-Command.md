## Implementación del patrón de diseño de comandos

El patrón de diseño de `Command` consta de la clase `Invoker`, la `clase/interfaz Command`, las clases de comando `Concrete` y la clase `Receiver`. Teniendo eso en cuenta, en nuestro ejemplo, vamos a seguir la misma estructura de diseño.

Entonces, lo que vamos a hacer es escribir una aplicación simple en la que vamos a modificar el precio del producto que implementará el patrón de diseño de Command.

Dicho esto, comencemos con la clase `Product` de receptor, que debe contener la lógica empresarial base en nuestra aplicación:

```csharp
public class Product
{
    public string Name { get; set; }
    public int Price { get; set; }

    public Product(string name, int price)
    {
        Name = name;
        Price = price;
    }

    public void IncreasePrice(int amount)
    {
        Price += amount;
        Console.WriteLine($"The price for the {Name} has been increased by {amount}$.");
    }

    public void DecreasePrice(int amount)
    {
        if(amount < Price)
        {
            Price -= amount;
            Console.WriteLine($"The price for the {Name} has been decreased by {amount}$.");
        }
    }

    public override string ToString() => $"Current price for the {Name} product is {Price}$.";
}
```

Así que esta es nuestra clase de receptor, que tiene una lógica bastante sencilla. Simplemente aumentamos o disminuimos condicionalmente el precio del producto. Finalmente, tenemos el método `ToString`, para poder imprimir nuestro objeto.

Ahora la clase Cliente puede crear una instancia de la clase `Product` y ejecutar las acciones necesarias. Pero el patrón de diseño de `Command` establece que no deberíamos usar clases de receptor directamente. En su lugar, deberíamos extraer todos los detalles de la solicitud en una clase especial: `Command`.

Y eso es exactamente lo que vamos a hacer.

Lo primero que vamos a hacer es agregar la interfaz `ICommand`:

```csharp
public interface ICommand
{
    void ExecuteAction();
}
```

Solo para enumerar nuestras acciones de modificación de precios, agregaremos una enumeración simple `PriceAction` :

```csharp
public enum PriceAction
{
    Increase,
    Decrease
}
```

Finalmente, agreguemos la clase `ProductCommand`:

```csharp
public class ProductCommand : ICommand
{
    private readonly Product _product;
    private readonly PriceAction _priceAction;
    private readonly int _amount;

    public ProductCommand(Product product, PriceAction priceAction, int amount)
    {
        _product = product;
        _priceAction = priceAction;
        _amount = amount;
    }

    public void ExecuteAction()
    {
        if(_priceAction == PriceAction.Increase)
        {
            _product.IncreasePrice(_amount);
        }
        else
        {
            _product.DecreasePrice(_amount);
        }
    }
}
```

Como podemos ver, la clase `ProductCommand` tiene toda la información sobre la solicitud y en base a eso ejecuta la acción requerida.

Para continuar, agreguemos la clase `ModifyPrice`, que actuará como Invoker:

```csharp
public class ModifyPrice
{
    private readonly List<ICommand> _commands;
    private ICommand _command;

    public ModifyPrice()
    {
        _commands = new List<ICommand>();
    }

    public void SetCommand(ICommand command) => _command = command;

    public void Invoke()
    {
        _commands.Add(_command);
        _command.ExecuteAction();
    }
}
```

Esta clase puede trabajar con cualquier comando que implemente la interfaz `ICommand` y tambión almacenar todas las operaciones.

Ahora, podemos empezar a trabajar con la parte del cliente:

```csharp
class Program
{
    static void Main(string[] args)
    {
        var modifyPrice = new ModifyPrice();
        var product = new Product("Phone", 500);

        Execute(product, modifyPrice, new ProductCommand(product, PriceAction.Increase, 100));
           
        Execute(product, modifyPrice, new ProductCommand(product, PriceAction.Increase, 50));

        Execute(product, modifyPrice, new ProductCommand(product, PriceAction.Decrease, 25));

        Console.WriteLine(product);
    }

    private static void Execute(Product product, ModifyPrice modifyPrice, ICommand productCommand)
    {
        modifyPrice.SetCommand(productCommand);
        modifyPrice.Invoke();
    }
}
```

Este debería ser nuestro resultado:

![img01](https://raw.githubusercontent.com/FernandoCalmet/csharp-essential/main/.github/img/command/01.png)

Excelente. Podemos ver el orden de nuestras acciones y el precio correcto después de las modificaciones.

Teniendo en cuenta que estamos realizando un seguimiento de nuestras acciones en la clase Invoker, podemos usar eso para deshacer nuestras operaciones si queremos.

Entonces, intentemos eso.

## Implementación de la operación Deshacer en el patrón de diseño de comandos

Para implementar la operación Deshacer, comencemos con la modificación de la interfaz `ICommand` :

```csharp
public interface ICommand
{
    void ExecuteAction();
    void UndoAction();
}
```

Luego, modifiquemos la clase `ProductCommand` agregando el método `UndoAction`:

```csharp
public void UndoAction()
{
    if (_priceAction == PriceAction.Increase)
    {
        _product.DecreasePrice(_amount);
    }
    else
    {
        _product.IncreasePrice(_amount);
    }
}
```

Por supuesto, tambión tenemos que modificar la clase `ModifyPrice` agregando el método `UndoActions`:

```csharp
public void UndoActions()
{
    foreach (var command in Enumerable.Reverse(_commands))
    {
        command.UndoAction();
    }
}
```

Tenga en cuenta que no estamos utilizando el método Linq Reverse sino el `Enumerable.Reverse()`. Eso es porque el método Linq mutaría nuestra lista y no queremos eso. Todo lo que queremos es solo una lista invertida pero sin alterar la lista original en sí.

Ahora, cuando la clase Cliente llame al método `UndoActions`, iterará a través de todas las operaciones de la lista y ejecutará la operación opuesta a la requerida anteriormente.

Probemos eso:

```csharp
class Program
{
    static void Main(string[] args)
    {
        var modifyPrice = new ModifyPrice();
        var product = new Product("Phone", 500);

        Execute(product, modifyPrice, new ProductCommand(product, PriceAction.Increase, 100));
          
        Execute(product, modifyPrice, new ProductCommand(product, PriceAction.Increase, 50));

        Execute(product, modifyPrice, new ProductCommand(product, PriceAction.Decrease, 25));

        Console.WriteLine(product);
        Console.WriteLine();

        modifyPrice.UndoActions();
        Console.WriteLine(product);
    }

    private static void Execute(Product product, ModifyPrice modifyPrice, ICommand productCommand)
    {
        modifyPrice.SetCommand(productCommand);
        modifyPrice.Invoke();
    }
}
```

El resultado:

![img02](https://raw.githubusercontent.com/FernandoCalmet/csharp-essential/main/.github/img/command/02.png)

Todo funciona como debería.

## Mejorando la Solución

Hemos implementado el patrón de diseño Command en nuestra aplicación y no hay nada de malo en eso. Pero hay una falla en nuestra solución que no está relacionada con el patrón Command sino con la lógica empresarial en general.

Si tuviéramos que cambiar la cantidad disminuida de 25 a 2500, por ejemplo, ¿qué pasaría? Bueno, tenemos la protección para eso en el método `DecreasePrice` y no afectará el resultado, y tienes razón. Pero afectará las acciones de Deshacer.

Veamos como:

```csharp
Execute(product, modifyPrice, new ProductCommand(product, PriceAction.Decrease, 2500));
```

Este será el resultado:

![img03](https://raw.githubusercontent.com/FernandoCalmet/csharp-essential/main/.github/img/command/03.png)

Como puede ver, nuestro precio no ha bajado, pero la operación se ha conservado en nuestra tienda, lo que provocá que fallara la acción Deshacer.

Entonces, arreglemos eso.

Lo primero que vamos a hacer es modificar el método `DecreasePrice` en la clase `Product`:

```csharp
public bool DecreasePrice(int amount)
{
    if(amount < Price)
    {
        Price -= amount;
        Console.WriteLine($"The price for the {Name} has been decreased by {amount}$.");
        return true;
    }
    return false;
} 
```

Ahora, también podemos modificar la clase `ProductCommand`:

```csharp
public class ProductCommand : ICommand
{
    private readonly Product _product;
    private readonly PriceAction _priceAction;
    private readonly int _amount;

    public bool IsCommandExecuted { get; private set; }

    public ProductCommand(Product product, PriceAction priceAction, int amount)
    {
        _product = product;
        _priceAction = priceAction;
        _amount = amount;
    }

    public void ExecuteAction()
    {
        if(_priceAction == PriceAction.Increase)
        {
            _product.IncreasePrice(_amount);
            IsCommandExecuted = true;
        }
        else
        {
            IsCommandExecuted = _product.DecreasePrice(_amount);
        }
    }

    public void UndoAction()
    {
        if (!IsCommandExecuted)
            return;

        if (_priceAction == PriceAction.Increase)
        {
            _product.DecreasePrice(_amount);
        }
        else
        {
            _product.IncreasePrice(_amount);
        }
    }
}
```

Y eso es todo. Ahora, si iniciamos nuestra aplicación con una cantidad reducida de 2500, el resultado sería correcto:

![img04](https://raw.githubusercontent.com/FernandoCalmet/csharp-essential/main/.github/img/command/04.png)