The following mathematical functions are out of the box supported by Jace.NET:
* sin: [sine](http://en.wikipedia.org/wiki/Sine)
* cos: [cosine](http://en.wikipedia.org/wiki/Trigonometric_functions)
* asin: arcsine
* acos: arccosine
* tan: [tangent](http://en.wikipedia.org/wiki/Trigonometric_functions)
* cot: [cotangent](http://en.wikipedia.org/wiki/Trigonometric_functions)
* atan: arctangent
* acot: arccotangent
* loge
* log10
* logn
* sqrt: [square root](http://en.wikipedia.org/wiki/Square_root)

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