The following mathematical functions are out of the box supported by Jace.NET:
* sin: [Sine](http://en.wikipedia.org/wiki/Sine)
* cos: [Cosine](http://en.wikipedia.org/wiki/Trigonometric_functions)
* asin: [Arcsine](http://en.wikipedia.org/wiki/Inverse_trigonometric_functions)
* acos: [Arccosine](http://en.wikipedia.org/wiki/Inverse_trigonometric_functions)
* tan: [Tangent](http://en.wikipedia.org/wiki/Trigonometric_functions)
* cot: [Cotangent](http://en.wikipedia.org/wiki/Trigonometric_functions)
* atan: [Arctangent](http://en.wikipedia.org/wiki/Inverse_trigonometric_functions)
* acot: [Arccotangent](http://en.wikipedia.org/wiki/Inverse_trigonometric_functions)
* loge: [Natural logarithm](http://en.wikipedia.org/wiki/Logarithm)
* log10: [Common logarithm](http://en.wikipedia.org/wiki/Logarithm)
* logn: [Logarithm](http://en.wikipedia.org/wiki/Logarithm)
* sqrt: [Square root](http://en.wikipedia.org/wiki/Square_root)
* if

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
**Conditional based logic:**
```csharp
Dictionary<string, double> variables = new Dictionary<string, double>();
variables.Add("var1", 2.5);
variables.Add("var2", 3.4);

CalculationEngine engine = new CalculationEngine();
double result = engine.Calculate("if(var1 < var2, 23, 8)", variables);
```