 This class is for Json serialization. 

 In order to customize graph output we have to subclass JSONEncoder and implement our own 
 custom serialization using override default method.

 And then we pass this class into the json.dumps() method as cls kwarg

