The following mathematical functions are out of the box supported by Jace.NET:
* sin
* cos
* loge
* log10
* logn

### Examples
**Calculating the sine of 90:**
```csharp
CalculationEngine engine = new CalculationEngine();
double result = engine.Calculate("sin(90)");
```
**The logarithm of var1 to base var2:**
```csharp
Dictionary<string, double> variables = new Dictionary<string, double>();
variables.Add("var1", 2.5);
variables.Add("var2", 3.4);

CalculationEngine engine = new CalculationEngine();
double result = engine.Calculate("logn(var1, var2)", variables);
```