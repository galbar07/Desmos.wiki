 This class lets you hold complex function with complex computations.

***

 This class works like tree int the root it holds the operator , left side function , right side function and so on ... 

***

 This class implement complex_function interface which extends function.

***
* This class support the following methods on the top mentioned in the 
```
1. Plus-Add the plus operation and computes the value at point x between left function and right function
```
```
2. mul-Add the Times operation and computes the value at point x between left function and right function
```
```
3. div-Add the Div operation and computes the value at point x between left function and right function
```
```
4. min-Add the min operation and return the minimum  value at point x between left function and right function
```
```
5. max-Add the max operation and return the maximum  value at point x between left function and right function
```
```
6. comp-Add the comp operation and return the  value at point x on the left function and then compose it on the right function
```

You can create complexFunction in 3 simple ways:
* ComplexFunction(function f)
```
This call can create complexfunction with just one function
example:
ComplexFunction cf = new ComplexFunction(new Polynom("x^2"));
```
* ComplexFunction(String root,function left,function right ) 
```
This call can create complexfunction with just a string and two functions
example:
ComplexFunction cf = new ComplexFunction("Plus",new Polynom("x^2"),new Polynom("x^2"));
```
*  ComplexFunction(Operation root,function left,function right )
```
This call can create complexfunction with just an opreation and two functions
example:
ComplexFunction cf = new ComplexFunction(Operation.Plus,new Polynom("x^2"),new Polynom("x^2"));
```





