In order to create an Asphalt plugin you have to create a plugin class.

First, the class needs to implement `IModKitPlugin`.

```c#
public class SomeAsphaltPlugin : IModKitPlugin
{
}
```

Next we need to implement the methods required by the `IModKitPlugin`. This may look like follows:

```c#
public class SomeAsphaltPlugin : IModKitPlugin
{
    //defines the name of the plugin
    public override string ToString()
    {
        return "SomeAsphaltPlugin";
    }

    //returns the status of the plugin
    public string GetStatus()
    {
        return $"[v.1.0.0] Running...";
    }
}
```
To make the just created `ModKitPlugin` an asphalt plugin we add the `[AsphaltPlugin]` attribute to the class.

```c#
[AsphaltPlugin]
public class SomeAsphaltPlugin : IModKitPlugin
{
...
```

## Initialization Phases

Asphalt also introduces different initialization phases, which allow different checks and initializations to be performed.

### OnPreEnable

```c#
public void OnPreEnable()
{
}
```

Compatibility checks can be performed here, e.g. to check if all dependencys are loaded.

### OnEnable

```c#
public void OnEnable()
{
}
```

Here the entire initialization of the plugin can now be carried out, e.g. for the creation of objects.

_**Please use this method and not the constructor!**_

### OnPostEnable

```c#
public void OnPostEnable()
{
}
```

Use this method if you need something performed after the whole initialization process.