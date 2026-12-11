# Norm of a matrix
## Aim
To write a program to find the 1-norm, 2-norm and infinity norm of the matrix and display the result in two decimal places.
## Equipment’s required:

1.	Hardware – PCs

2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm:

1. Get the input matrix using np.array()   
	
2. Find the 1-Norm , 2-Norm and Infinite-Norm of the matrix using np.linalg.norm()
	
3. Print the norm of the matrix in two decimal places.
	
## Program:

```Python

'''
Developed by: Tharun S
RegisterNumber: 212225240174
'''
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
n="{:.2f}".format(ans)
print(n)


# Infinity Norm of a Matrix

import os 
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np 
mat=np.array(eval(input()))
ans=np.linalg.norm(mat,np.inf)
n="{:.2f}".format(ans)
print(n)


```
## Output:
### 1-Norm of a Matrix

<img width="830" height="410" alt="image" src="https://github.com/user-attachments/assets/1c11fa30-8404-4a98-889d-6f19b88194f9" />


### 2-Norm of a Matrix

<img width="798" height="469" alt="image" src="https://github.com/user-attachments/assets/43003eaf-010c-4cfb-b4fa-8d469f84ed3b" />


### Infinity Norm of a Matrix

<img width="813" height="406" alt="image" src="https://github.com/user-attachments/assets/6eb3c501-0395-41f5-aafd-141c503144f2" />


## Result
Thus the program for 1-norm, 2-norm and Infinity norm of a matrix are written and verified.
