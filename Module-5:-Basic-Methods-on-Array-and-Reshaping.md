# Add, Remove and Sort
## Adding an Element
- Create a NumPy array

![pasted image 0](https://user-images.githubusercontent.com/65155038/156887863-b524c11e-2e12-4c5b-aa4b-c58d3eb765f6.png)

- You can use append method to add an element in a NumPy array

![image 25](https://user-images.githubusercontent.com/65155038/156887895-259de5df-ec9a-45b5-96ef-4f67d84476c0.png)


- You can also add an element to a Python list using np.append() method. But the returned object is a NumPy array
- You can also add a list of elements. Try doing this by yourself. For example, 
```
np.append(arr, [11, 22])
```

![image 26](https://user-images.githubusercontent.com/65155038/156887954-634a736b-218f-463b-9899-5c0b73d55e68.png)

## Caution!!!
- A NumPy array doesn’t support append() method directly on the array. The given snippet will clear this.

![image 27](https://user-images.githubusercontent.com/65155038/156887985-327015e1-ee5a-4949-853b-66d3c94ca6ee.png)

- But a Python list supports append() method directly on the Python list.

![pasted image 0](https://user-images.githubusercontent.com/65155038/156888004-215781a8-0bc9-45ef-b721-bc6025d9e442.png)

## Removing an Element
- You can remove an element from an array using delete method of NumPy. See the snippet below.

![image 29](https://user-images.githubusercontent.com/65155038/156888028-ae12717b-ad79-497f-abdb-7362dc09ad5c.png)

- You can also remove an element from a Python list using np.delete() method. Didn’t get the point here? No worries. Execute the given set of code in your Notebook and observe the result.

![pasted image 0](https://user-images.githubusercontent.com/65155038/156888074-220987a9-b218-4dcd-9d89-7c080bc0a711.png)

## Sorting an Array
- You can quickly sort an array in ascending order as:

![pasted image 0](https://user-images.githubusercontent.com/65155038/156888144-9df41786-df97-45c1-8bf4-c7c783570347.png)

- You can sort a NumPy array or a Python list by using ‘.sort()’ directly on the array or the list. You can try this by yourself.

## Reshaping an Array
### Can you reshape an array? 
### YES!
- Using __np.reshape()__ will change the shape of your array
- Also, there won’t be any changes in the original data other than the shape
- **Caution:** Whenever you use reshape() method, you need to make sure that the array you want to produce after reshaping needs to have the same number of elements as the original array.
- Suppose you have an array with 24 elements. If you want to reshape this array, you need to make sure that your new array also has a total of 24 elements. You can reshape this array into (8, 3) or (6, 4) or (12, 2) an so on as these array will also have total of 24 elements (8 x 3 = 24, 6 x 4 = 24, 12 x 2 = 24)
- Create an array with 24 elements in it.

![image 31](https://user-images.githubusercontent.com/65155038/156889262-830ced16-9d9f-41e5-afed-8eecb2ff1cbe.png)

- Use __np.reshape()__ to change the shape of arrays as shown in the code snippet here.
- Array with shapes (8, 3), (6, 4) and (2, 12) have 24 elements in it.
- All of these three arrays have the same values that were present in the initial array __‘arr’__

![image 32](https://user-images.githubusercontent.com/65155038/156889345-c3ef57b9-e3b6-4ef8-b572-a3a480c46826.png)

## Reshaping a Python List

Using np.reshape() you can change the shape of a Python list but the returned object is of type numpy.ndarray.

![image 33](https://user-images.githubusercontent.com/65155038/156889407-eeb3a411-ddfa-4ef8-867b-ba683c711474.png)

## Using reshape() directly on Array

- You can use reshape() method directly on the NumPy array

![image 34](https://user-images.githubusercontent.com/65155038/156889455-8cf00e30-c37f-40e9-968f-c9d6e4c9f8ea.png)

- __Caution!!!__ Using reshape() method on a Python list will throw an ‘AttributeError’