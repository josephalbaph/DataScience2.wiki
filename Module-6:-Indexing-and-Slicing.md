# Positive Indexing
## Rows and Columns Indexes in an Array

![image](https://user-images.githubusercontent.com/65155038/156891292-e2935bc5-f8cb-40b5-8e6f-2c527fe077ba.png)

![image](https://user-images.githubusercontent.com/65155038/156891323-fdbb0f48-808c-4779-8227-db9c7c4c7ae1.png)

- Conclusion If you want to get 4th element from an array, you should extract the element that is present at index 3.
- Generalizing If you want to get the nth element from an array, you should extract element that is present at index (n-1).
## Positive Single Indexing in an Array

- Say you have an array with elements: 10, 20, 30, 40 in it. You want to get the 3rd element from the array. Use square brackets [] and pass the index number (2 in this case) in that square brackets as you used to do for Python lists.

![image 42](https://user-images.githubusercontent.com/65155038/156891409-c57d6e44-8d3c-424e-9f6b-bf8c3f878157.png)

- Did you get to know the dimension of the array? No? The dimension of the array is 1.
- How you used to extract an element from a nested list in Python? Remember? No? Cool. No worries. You will remember once you jump to below part.
## Positive Single Indexing in Python Nested List

- The below snippet will help you remember how to get one element from a Python nested list.

![image 43](https://user-images.githubusercontent.com/65155038/156891432-31295a72-d92c-49af-ae21-8b2625b30770.png)

## Positive Single Indexing in a NumPy Array
- The array here is of dimension 2. You can compare Python nested list and a NumPy 2 - D array.
- In NumPy 2 - D array, when you pass a single index in the square bracket, it will give you the entire row present at that index.
- You can pass comma - separated values in the square bracket to get one element from a particular row and a particular column.

![image 44](https://user-images.githubusercontent.com/65155038/156891490-fd5583b1-ddab-4b55-b10d-53293d80e539.png)

In the snippet shown here, num_arr[0, 0] will get you the element present at row indexed at 0 and column indexed at 0. Try num_arr[0][0] in your Notebook

## Positive Index Intervals in a NumPy Array
- You can use semicolon (:) while indexing to get slices of elements from NumPy array.
- In the snippet, num_arr[0, 0:2] will get you the row indexed at 0 and the columns indexed from 0 (inclusive) to 2 (exclusive).
- This is also known as slicing an array.

![image 45](https://user-images.githubusercontent.com/65155038/156891563-810292e5-2525-4523-9c1d-e19a43a6b7b6.png)

- You can slice rows and columns as shown in the snippet.

![image 46](https://user-images.githubusercontent.com/65155038/156891625-f7404123-1b32-41f3-b796-bb293a810701.png)

- In the snippet, num_arr[1:3, 2:4] will get you the rows starting from index 1 to rows ending at index 3 (exclusive, means excluding 3) i.e. row 1 and row 2, columns starting from index 2 and ending at index 4 (exclusive) i.e. column 2 and column 3.

![image 47](https://user-images.githubusercontent.com/65155038/156891646-a707661b-e582-45e5-928d-a1dd4a7ca1e9.png)

