## How to use

#### Add package
```
dotnet add package GravatarExtensions
```

#### Code
```csharp
using GravatarExtensions;

public class MyClass
{
    public void MyMethod(string email)
    {
        var gravatar = email.ToGravatar();
    }
}
```