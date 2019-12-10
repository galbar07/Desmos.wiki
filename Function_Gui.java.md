This class lets you do the following things:

***

initFromFile(String file)
```
This method lets you receive Functions in the form of string and puts them in an arrayList of the class as functions after using initfromastring off course 
```
saveToFile(String file)
```
This method lets you write to file all the functions that you have in the the data structure , in the form of String 
```
drawFunctions(int width, int height, Range rx, Range ry, int resolution)
```
This method lets you draw the functions that you have in your data structure by using Stddraw libary
This method receive width and height as the set them as the canvassize  , and the range of X and Y and draw the functions in the resolution the user entered.

```
drawFunctions(String json_file)
```
This method let you draw functions that you have in your data structure by reading from a file in the format of Json.
Valid Json format :
{
	"Width":1000,
	"Height":600,
	"Resolution":200,
	"Range_X":[-10,10],
	"Range_Y":[-5,15]
}


```