The following mathematical operations are supported by Jace.NET:
* Addition: +
* Subtraction: -
* Multiplication: *
* Division: /
* Modulo: %
* Exponentiation: ^
* Negation: !

### Examples
**Calculating the addition of var1 and someOtherVar:**
```csharp
CalculationEngine engine = new CalculationEngine();

Dictionary<string, double> variables = new Dictionary<string, double>();
variables.Add("var1", 2);
variables.Add("someOtherVar", 4.2);

double result = engine.Calculate("var1 + someOtherVar", variables );
```

**Calculating the modulo:**
```csharp
CalculationEngine engine = new CalculationEngine();

Dictionary<string, double> variables = new Dictionary<string, double>();
variables.Add("var1", 2);

double result = engine.Calculate("5 % (2 + var1)", variables );
```

**Scientific Notation:**
```csharp
CalculationEngine engine = new CalculationEngine();

Dictionary<string, double> variables = new Dictionary<string, double>();
variables.Add("var1", 2);

double result = engine.Calculate("var1 + 2E-3)", variables );
```