## Crear clases abstractas

Para crear una clase abstracta, usamos la palabra clave `abstract`. El único propósito de la clase abstracta es heredarse y no se puede instanciar:

![img01](https://raw.githubusercontent.com/FernandoCalmet/csharp-essential/main/.github/img/abstracts/01.png)

Una clase abstracta puede contener métodos abstractos. Un método abstracto no contiene implementación, solo una definición con la palabra clave `abstract`:

```csharp
public abstract void Print(string text);
```

Para implementar un método abstracto en la clase que deriva de una clase abstracta, necesitamos usar la palabra clave `override`:

```csharp
public override void Print()
{
    //method implementation
}
```

Como pudimos ver en una imagen anterior, una clase abstracta no tiene que tener ningún miembro abstracto, pero lo más importante es que si una clase tiene al menos un miembro abstracto, esa clase debe ser una clase abstracta. De lo contrario, el compilador informará un error:

![img02](https://raw.githubusercontent.com/FernandoCalmet/csharp-essential/main/.github/img/abstracts/02.png)

## Clases Selladas

Si queremos evitar que se herede nuestra clase, necesitamos usar la palabra clave `sealed`. Si alguien intenta usar una clase sellada como clase base, el compilador arrojará un error:

![img03](https://raw.githubusercontent.com/FernandoCalmet/csharp-essential/main/.github/img/abstracts/03.png)