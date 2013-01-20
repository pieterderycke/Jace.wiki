### What does it do?
Jace.NET can interprete and execute strings containing mathematical formulas. These formulas can rely on variables. If variables are used, values can be provided for these variables at execution time of the mathematical formula.

Jace can execute formulas in two modes: in interpreted mode and in a dynamic compilation mode. If dynamic compilation mode is used, Jace will create a dynamic method at runtime and will generate the necessary MSIL opcodes for native execution of the formula. If a formula is re-executed with other variables, Jace will take the dynamically generated method from its cache. It is recommended to use Jace in dynamic compilation mode.

### How do I use it?
The easiest way to start using Jace.NET in your project is to use NuGet. Right click on your project in Visual Studio and choose “Manage NuGet Packages”. Jace can be used in all .NET, Windows Store, Windows Phone 7 and Windows Phone 8 applications.

To start using the Jace.NET calculation engine, create a new instance of the calculation engine class. This class can be used in a couple of ways.