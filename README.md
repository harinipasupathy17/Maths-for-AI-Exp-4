# Exp-04---Eigen-Values-and-Eigen-Vectors
### Name: Harini P
### Reg no: 212224230082
# Aim:
To write a python program to find the Eigenvalues and Eigen Vectors

# Equipment’s required:
Hardware – PCs
Anaconda – Python 3.7 Installation / Moodle-Code Runner
# Algorithm:
### Step1 : Read the given square matrix.
### Step 2: Import the NumPy library and store the matrix in array form.
### Step 3:Using np.linalg.eig(), obtain the eigenvalues and eigenvectors of the given matrix.
### Step 4: Display the eigenvalues and the corresponding eigenvectors.
# Program:
```
import numpy as np
A = np.array([[4,2],[2,4]])
values, vectors = np.linalg.eig(A)
print("Eigen values are", values, "and Eigen Vectors are", vectors)
```
# Output:
<img width="1302" height="178" alt="image" src="https://github.com/user-attachments/assets/e8ebc38e-89a9-4612-ab28-2c1dfe3106fc" />

# Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
