# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
# 1.Start the algorithm.
# 2.Set OPENBLAS_NUM_THREADS to "1" to limit BLAS threads.
# 3.Import numpy as np.
# 4.Read input expression from standard input using input().
# 5.Evaluate the input and convert it into NumPy array mat.
# 6.Compute the 1-norm of mat using np.linalg.norm(mat, 1).
# 7.Format the 1-norm to two decimal places and print it.
# 8.Read input expression for the 2-norm and convert to NumPy array mat.
# 9.Compute the 2-norm of mat using np.linalg.norm(mat, 2).
# 10.Format the 2-norm to two decimal places and print it.
# 11.Read input expression for the infinity norm and convert to NumPy array mat.
# 12.Compute the infinity norm of mat using np.linalg.norm(mat, np.inf).
# 13.Format the infinity norm to two decimal places and print it.
# 14.Verify all norm values are displayed to two decimal places.
# 15.Stop the algorithm.
## Program:
```Python
# Register No: 212225100028
# Developed By: Monika V 
# 1-Norm of a Matrix

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,1)
norm_of_matrix="{:.2f}".format(ans)
print(norm_of_matrix)


# 2-Norm of a Matrix

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,2)
norm_of_matrix="{:.2f}".format(ans)
print(norm_of_matrix)


# Infinity Norm of a Matrix

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,np.inf)
norm_of_matrix="{:.2f}".format(ans)
print(norm_of_matrix)



```
## Output:

### 1-Norm of a Matrix

<img width="1164" height="694" alt="image" src="https://github.com/user-attachments/assets/87c03c3e-b7cf-46bd-985e-0233e95d9191" />
### 2-Norm of a Matrix
<img width="1190" height="702" alt="image" src="https://github.com/user-attachments/assets/9fbf16ea-3020-4a9c-9106-258f9d9a4f12" />



### Infinity Norm of a Matrix
<img width="1146" height="658" alt="image" src="https://github.com/user-attachments/assets/ed2191db-8138-43b9-963a-94c0eac449f1" />


## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
