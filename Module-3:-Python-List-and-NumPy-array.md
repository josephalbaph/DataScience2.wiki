# Array in NumPy
## What is an Array in NumPy?
- Like list in Python an array is a data structure in NumPy.
- An Array in NumPy can hold collection of ordered elements
- An array in NumPy can hold data of same type
## More Information About Arrays
- You might occasionally hear an array referred as **‘ndarray’**, which is shorthand for **‘N - dimensional array’.**
- **1D array, 2D array, ndarray, Vector, Matrix**
- An N - dimensional array is an array with **n** number of dimensions, for example **1-D** or one dimensional array, **2-D** or two dimensional array and so on.

![image](https://user-images.githubusercontent.com/65155038/156885018-8959bc99-71e3-447c-9b47-3cf27636df08.png)

- A vector is nothing but a single row or a single column in NumPy array.
- Matrix refers to an array with more than one rows or columns.

# Create NumPy Array from Python List
1. Create a Python List

![image](https://user-images.githubusercontent.com/65155038/156885098-73086d24-be2c-407a-b314-6cf82dfca046.png)

2. Import NumPy
3. Pass the Python list in np.array().

![image 2](https://user-images.githubusercontent.com/65155038/156885206-76ead99b-18f1-4c08-98b5-6652affbdc96.png)

# Compare Python List and NumPy Array

| Python List VS | NumPy Array |
| --- | --- |
} Can contain data of different data types | Can contain data of same data type |
| Takes huge amount of time and memory for numerical computations of large data | Very cheap in terms of time and memory for numerical computations of large data |

## Compare Python List & Numpy Array
- Create two lists:

![image 4](https://user-images.githubusercontent.com/65155038/156885499-a39dbde7-50fa-4d6f-84a3-191f42232a7f.png)

- Import NumPy and Create two numpy array using two Python lists:

![image 5](https://user-images.githubusercontent.com/65155038/156885574-71afa618-4530-4721-a8c5-310a1e516bc5.png)

- Define a function that will perform element wise addition of two Python lists.

![image 6](https://user-images.githubusercontent.com/65155038/156885596-06bed4f6-f1da-4466-9e89-deb44f3b6566.png)

- Define a function that will perform element wise addition of two NumPy arrays.

![image 7](https://user-images.githubusercontent.com/65155038/156885648-3b892c9e-b57b-414e-9e56-86d9b3a51ee6.png)

- Notice the time taken by both the functions (i.e. list_sum() and numpy_arr_sum()) to perform same task.

![image 8](https://user-images.githubusercontent.com/65155038/156885720-8085216d-6703-4049-9b32-f8f8d85a96db.png)

- You can observe here, the time taken by python list to do the element wise sum is much much more than the NumPy arrays.