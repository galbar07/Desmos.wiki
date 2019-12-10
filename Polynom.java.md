This class represents a polynom which compose of monoms that supports the following functionality : 

***
Public polynom()  
```
deafault constructor ,  build a new polynom with Monom “0”. 
```
***
Public Polynom (String s)
```
receive a String and try to make it a Polynom represent as arraylist of Monoms.
```  
public double f (double x) 
```
Receive a double variable and returns the value of the Polynom at the point x 
``` 
public void  add (Polynom_able p1)   
```
Recieve Polynom_able and add it to Polynom using itreator  
```
public void add (Monom) 
```
Recieve Monom and add it to the polynom itself  
if the polynom is empty then add it,if it has the same power add it to each other 
else add it and use list.sort using the compreator. 
```
public void subtract ( Polynom_able p1)   
```
Recieve Polynom_able and create new polynom and then multiply it by -1 
and then add it to the current polynom 
```
public void multiply (polynom_able p1)  
``` 
Recieve Polynom_able and than multply it with another polynom using a new polynom and then copy the list to the current polynom 
 ```
public Boolean isZero (Polynom_able p1)
```
checks to see if the Polynom is the zero polynom 
``` 
public double root (double xo, double x1, double eps) 
```
checks to see if there exists a point c such that f(c)=0 between x0 and x1 by checking each time that f(x0)>0 and f(x1)<0 without loss of generality and then find the middle between the points = mid without loss of generality  switch x1 = mid and check again until f(mid)>epsilon and then return mid   
```
public Polynom_able derivative()  
```
create new Polynom using the current polynom and do a derative to it 
```

public double area (double x0, double x1, double eps) 
```
Calculate function area between xo and x1, only the postive area! 
if x0 > x1 than swap between them by using division into small rectangles (|x1x0|/eps) and than multiply them in epsilon and then sum them all , stop when we reach x1 
```
public Iterator <Monom> iterator () 
```
Create new itreator and return it 
```
public void multiply (Monom m1) 
```
Receive Monom and multiply it in the Polynom and update the Polynom 
```
