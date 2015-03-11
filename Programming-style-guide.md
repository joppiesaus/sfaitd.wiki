In case you contribute to the code of sfaitd, you should hold yourself to some conventions, because that makes the code easier to read and maintain.

### Variables
Private: `private int somePrivateVariable = 0;`

Public:  `public int SomePublicVariable = 0;`

### Methods
Naming same as variables.(`private void method(string argument)`, `public void Method(string argument)`);

Arguments: `public void DoStuff(int someArgument)`

In case of name collisions in constructors, use `_`.
Example:
```
   public BazClass(string _name, int apples)
   {
      this.name = _name;
      this.Apples = apples;
   }
```

### Getters and setters
Use getters and setters only when needed.
`public int Variable { get; private set; }`

Not `public int Variable { get; set; }` but `public int Variable = 0;`

### Other
Never have an unclear name to anything. If inv means inventory, do inventory, not inv, because some people will have a hard time figuring inv out.
