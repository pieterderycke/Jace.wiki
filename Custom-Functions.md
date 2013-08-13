Custom functions are supported in Jace.NET 0.8 and higher. They allow programmers to add additional functions besides the ones already supported (sin, cos, asin, …). Functions are required to have a unique name (this name is case insensitive). The existing functions cannot be overwritten.

### Examples
**Adding a function for calculating the absolute value:**
```csharp
CalculationEngine engine = new CalculationEngine();
engine.AddFunction("abs", (Func<double, double>)((a) => Math.Abs(a))):
double result = engine.Calculate("abs(-42)");
```