- ~~Current implementation is tested using 4,8,16 and 32 number of nodes. The networkx library is used to compute the total number of spanning trees from the networkx graph object. And compared with the fhe algorithm's results. In each of the test cases algorithm computed a close approximate to the correct result.~~
- ~~However, with each iteration the algorithm requires more ram. Which with 32 nodes rose up to 50GB.~~
(https://github.com/microsoft/SEAL/issues/365).
- ~~It seams that while compiling the fhe code the compiler unfolds each loop and computes the temporary values. (not sure about this part). Therefore in each iteration with increasing loop sizes the algorithm uses more ram.~~
- ~~There is a solution suggested in the discussion, but it was not applicable to my implementation.~~
- ~~Searching for a better solution still.~~
- Looked online resources for a solution and found out that a similar situation is previously disccussed.
- Instead of using temporary values to mask and get wanted cipher-text positions to use in computation, a matrix based implementation is used. For implementation check other pages.
- With this new implementation, the ram usage is constant throughout the iterations. 
- Tested the new implementation with number of nodes between 4-64.