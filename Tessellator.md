The Tessellator Object is the main class that will create resources and graphics for any ```<canvas>``` element.

###Arugments
 - Tessellator(void)  
This will create a new Tessellator object with default properties. The Tessellator.context object is populated with a new ```<canvas>``` element that has its css height and width automatically set to "100%". After creating such an object the ```Tessellator.canvas``` object can be extracted and appended to the DOM tree. It can also be extracted and passed to a Tessellator.TextureVideo to behave as a standard texture in an existing Tessellator object.
 - Tessellator(DOMElement)  
This will create a new Tessellator object with default properties. The argument passed must be a ```<canvas>``` element or an exception will be thrown.
 - Tessellator(String)  
This will create a new Tessellator object with default properties. The argument passed is assumed to be an existing dom element's id and will automatically call ```getElementById()```.
 - Tessellator(..., Object)
This will create a new Tessellator object with custom properties defined by the object. The '...' argument is any of the previous specification listed so you can pass a DOMElement or a String as the '...' argument.
