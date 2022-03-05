# Attributes
- The number of dimensions and items in an array is defined by its shape.
- The dimensions are also called as axes.

![pasted image 0](https://user-images.githubusercontent.com/65155038/156885827-332e7764-d82c-4f76-83ad-25875d8e2f3d.png)

- Suppose, if you have a 2D array that looks like this:

![image 9](https://user-images.githubusercontent.com/65155038/156885873-8ff8e6cd-247b-450f-a08f-78fce3954962.png)

- In this case your array has two axes. First axes has length of two and the second axes has length of 3. See the image below

![image 10](https://user-images.githubusercontent.com/65155038/156885908-64285ecd-82c2-4ad5-9353-693d5434d756.png)

# Shape, Size and Data Type of an Array
## Create a NumPy Array
- Import NumPy and create a NumPy array
​
![pasted image 0](https://user-images.githubusercontent.com/65155038/156885957-93a64fac-c9bc-4371-9b6c-fc6cd3258773.png)
​
## Size of an Array

- NumPy array has an attribute called size that tells you the total number of elements in the array
- You can check the size of a NumPy array using the ‘.size’ method. This method will return you total number elements present in the array
​
![image 12](https://user-images.githubusercontent.com/65155038/156886026-6eb3950b-f8ab-4682-9efb-bb5841238a0b.png)

​
## Data Types of Array
- You can check type of data present in the NumPy array using ‘.dtype’ method. The data type of array ‘arr’ is ‘int’ (integer). Here, ‘32’ is related to memory allocation.
​​
![image 13](https://user-images.githubusercontent.com/65155038/156886088-4a53ab63-9940-4215-b5a5-1bec6ccbac87.png)

Note: If you have a 64 bit computer, dtype might be displayed as int64 and if you have 32 bit, it might be displayed as int32

## Shape of an Array

- An array has an attribute called shape that tells you the number of items along each axis.
- If we have an array that has two axis, the shape attribute will tell you total number of rows and columns in that array
- The shape attribute/method of NumPy returns a tuple of integers that represents the number of items along each axis.

Consider the given array 

![image 14](https://user-images.githubusercontent.com/65155038/156886172-e5c5dc17-9866-4280-842c-3464f6e64c27.png)
​
You can check the shape of a NumPy array using a method ‘.shape’. In array ‘arr’, there are 4 rows and 3 columns.
​
![image 15](https://user-images.githubusercontent.com/65155038/156886198-afb9a037-afed-4d6c-802f-c88109544d9d.png)

​# Dimension of an Array

Consider the given array 
​
![image 15](https://user-images.githubusercontent.com/65155038/156886198-afb9a037-afed-4d6c-802f-c88109544d9d.png)

- An array has an attribute called dimension that tells you the number of axis in the array.
- You can check the number of dimensions of a NumPy array using ‘.ndim’ method. The array ‘arr’ is 2 dimensional (i.e. the array has two axis)

![image 16](https://user-images.githubusercontent.com/65155038/156886291-7311fa4a-b1e0-4162-910f-0ef6a550f1bf.png)

## type() function and dtype method
- Everything in Python is an object.
- Suppose you have an object, if you want to know what type of object is that, you will use type() function to know about it.
- Now you know the object is a NumPy ndarray. If you want to know the type of data present in that array, you will use method ‘.dtype’. This is also called type of NumPy array.
​
![image 17](https://user-images.githubusercontent.com/65155038/156886352-d3fdbb12-8a34-48b7-9b7f-61c9707216cd.png)

## Caution: dtype method on Python Lists
- This is to be taken care that Python Lists don’t support ‘.dtype’ method or any other methods supported by a NumPy array

![image 18](https://user-images.githubusercontent.com/65155038/156886402-3f0d8086-fd3a-4ed2-a269-df2b094d60a8.png)

# Creating Basic NumPy Arrays
## array( )
- You can use array() function to create a numpy array.
- You can see here the first row in arr is nothing but the first inner list [1, 2, 5, 7] and similarly the other rows are other inner lists index wise.
​
​![pasted image 0](https://user-images.githubusercontent.com/65155038/156887486-521e490c-fd00-4eb8-be8b-829c428caaf7.png)

## arange( )
- Use arange() function to create collection of continuous integers.
​​
![pasted image 0](https://user-images.githubusercontent.com/65155038/156887514-222004ab-a572-465f-a6cc-692231e51e56.png)

Here 10 means - arange will generate first 10 integers starting from 0. Similarly if you pass 5 in bracket, it will generate numbers from 0 to 4 (i.e. first 5 integers) [ 0, 1, 2, 3, 4 ]

## zeros( )

- If you want to create a collection of zero values, you can use the zeros() function available in NumPy.
- The zeros() function creates an n-dimensional array of zeros. If no shape is specified, then it will create a one-dimensional array:
- For instance, 5 means - it will generate 5 zeros.

![image21](https://user-images.githubusercontent.com/65155038/156887581-d5ee2588-4afd-411e-87c0-a6b3a7c4f007.png)

## ones( )

- In case you want collection of ones, NumPy has a function called ones().
- Here 4 means - ones() will generate 4 ones.
​​
![pasted image 0](https://user-images.githubusercontent.com/65155038/156887667-eff13a3d-e558-44c8-aa97-6b5a47199657.png)

## linspace( )
- linspace() generates values which are equally spaced from each other.
​
![image 23](https://user-images.githubusercontent.com/65155038/156887713-89ed4744-b1ff-4d48-b04b-9bbd3f0fa55a.png)
​
- If you don’t pass ‘num’ argument, it will generate 50 equally spaced values.