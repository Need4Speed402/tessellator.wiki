This is essentially a wrapper for shaders in WebGL. It is ether a ```VERTEX_SHADER``` or a ```FRAGMENT_SHADER``` to be pared by a [```Tessellator.Program```](Program).

This is a resource so it includes a ```.dispose()``` function and is added to the global list of resources located in the main [```Tessellator```](Tessellator) context.

###Constructor
 - ```Tessellator.Shader(Tessellator tessellator, <optional>type)```  
This will create a shader with the passed [```Tessellator```](Tessellator) to be the context that the shader will run appon. A shader created with 'Tessellator A' will not work with a [```Tessellator.Program```](Program) from 'Tessellator B'. The type is ether a [```Tessellator.VERTEX_SHADER```](Contant) or a [```Tessellator.FRAGMENT_SHADER```](Contant) constant. If omitted, then the type will have to be set by the ```.create()``` function later.

###Functions
 - ```.create(type)```  
The supplied type value must be a [```Tessellator.VERTEX_SHADER```](Contant) or a [```Tessellator.FRAGMENT_SHADER```](Contant) constant. This will tell the shader what type it is. This needs to be called before passing the code to the shader. The type may also be passed in the constructor so calling this function map not be needed.  
  - NOTE: you may reset the exciting type that this shader is set with as long as the shader has not compiled yet.  
  - THROWS: if the shader is already complied and ready  

***

 - ```.isReady()```  
  - RETURNS: a boolean that is true if the shader is ready to be used.  
  - NOTE: a shader can be added to a [```Tessellator.Program```](Program)  even though the shader is not ready. It will simply wait for the shader until it is ready.  

***

 - ```.load(String source)```  
This shader will compile the source code passed at this point, the shader is ready.
  - NOTE: ```.source``` will be set with the source string object passed.  
  - SEE: ```.getSource()```  
  - THROWS: if the source object is null.  

***

 - ```.loadDOM(DOMElement dom)```  
this will aquire the text from the dom element pass it to the ```.load()``` function.

***

 - ```.loadRemote(String url)```  
this will load the url and pass resource to the ```.load()``` function.

***

 - ```.getSource()```  
  - RETURNS: the source code of the shader if it is available.  
  - NOTE: if the shader is not compiled (```.load()``` was not called) this will return null.

***

 - ```.dispose()```  
this will release all resources associated with this shader. When done using this shader, call this function or else the shader will never be removed from graphics memory.

###Internal
 - ```.onLink[Tessellator.Shader shader]```  
this is a function that will be called by a [```Tessellator.Program```](Program) when this shader is linked to it.  
  - DEFAULT: empty function  
  - SEE: [```Tessellator.Program```](Program)  

***

 - ```.onProgramLoad[Tessellator.Shader shader]```  
this is a function that will be called by a [```Tessellator.Program```](Program) when the program that has this shader linked is loaded and ready.  
  - DEFAULT: empty function  
  - SEE: [```Tessellator.Program```](Program) 
