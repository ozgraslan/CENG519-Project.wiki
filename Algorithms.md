### Implementation of Total numbers Total number of Spanning Trees in a Graph has two main steps
- Given the Adjacency Matrix of the graph, compute the Laplacian Matrix.
- Compute the co-factor of any element of the Laplacian Matrix.

Therefore, any co-factor of the Laplacian Matrix will give us the total number of spanning tress of the given graph. (For the proof please check [link](https://en.wikipedia.org/wiki/Kirchhoff%27s_theorem))

### Computing the laplacian matrix (from a given adjacency matrix)  
- Elements in each row is summed to compute the degree matrix.
- Element-wise subtraction of adjacency matrix from the degree matrix.

### Computing the co-factor (Determinant computation)  
To make the implementation easier, the co-factor is chosen as the determinant of the matrix obtained from removing the first row and the first column. Moreover, to compute the determinant in a feasible time (O(n^3)), LU decomposition is used. Since A = L*U and then det(A) = det(L) * det(U). For a lower triangular with diagonal elements of 1 and a upper triangular matrix with diagonals (U00, U11, ..., Unn), the determinant is equal to det(A) = U00 * U11 * ... * Unn.  
For the LU decomposition [Doolittle Algorithm](https://www.geeksforgeeks.org/doolittle-algorithm-lu-decomposition/) is used.

### Doolittle Algorithm   
The algorithm iteratively computes the rows of the upper triangular and the columns of the lower triangular matrices. Which can be implemented as matrix multiplications:
```python
upper = np.zeros((n,n))
lower = np.zeros((n,n))
upper[0,:] = laplacian[0,:]
lower[:,0] = laplacian[:,0] / upper[0,0]
for i in range(1,n):
    difference = laplacian[i,:]- np.matmul(lower, upper)
    upper[i,:] = difference[i,:]
    lower[:,i] = difference[:,i] / upper[i,i]
```
where the matrix nxn. (For our purposes n is the number of nodes in the graph.)