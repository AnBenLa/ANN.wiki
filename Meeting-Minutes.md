**Beginning:**  
At first, JavaScript was chosen as programming language.  
The input layers are represented as one line.  
The line could contain any number of elements -> arbitrary size of input.  
For multiplying these matrices with weights, a matrix multiplication has to be implemented.  

First questions:
How much input data -> how many neurons?  
How many layer?  
How much output data -> how many output neurons (0-9 so 10)?

Depending on these numbers the matrix dimensions are defined.  
Main idea: the layer before defines the input for the next layer 
-> input size: height;  input next layer: width;

Now activation functions have to get defined:  
Important is that these functions are nonlinear.
Possible functions that can be used in our implementation: sigmoid, hyperbolic tangent ...  
have a look on https://towardsdatascience.com/coding-neural-network-forward-propagation-and-backpropagtion-ccf8cf369f76  

First approach: using sigmoid for each layer  

**Forward Propagation**:  
multiplyiy the matrices of each layer with the following layer-matrix and the activation function

