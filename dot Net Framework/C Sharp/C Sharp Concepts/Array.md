- C# provides numerous built-in classes to store and manipulate data. One example of such a class is the **Array** class.

- An array is a data structure that is used to store a collection of data. You can think of it as a collection of variables of the **same type**.

- For example, consider a situation where you need to store 100 numbers. Rather than declare 100 different variables, you can just declare an array that stores 100 **elements**.

- Since arrays are **objects**, we need to instantiate them with the **new** keyword

- Arrays in C# are zero-indexed meaning the first member has index 0, the second has index 1, and so on.

- We can provide initial values to the array when it is declared by using curly brackets:

- We can omit the size declaration when the number of elements are provided in the curly braces

- We can even omit the **new** operator. The following statements are identical to the ones above


# Arrays & loops

It's occasionally necessary to iterate through the elements of an array, making element assignments based on certain calculations. This can be easily done using loops.

For example, you can declare an array of 10 integers and assign each element an even value with the following loop:

```
int[ ] a = new int[10];
for (int k = 0; k < 10; k++) {
  a[k] = k*2;
}
```


# Multidimensional Arrays

An array can have multiple dimensions. A **multidimensional** array is declared as follows:

type[, , … ,] arrayName = new type[size1, size2, …, sizeN];

For example, let's define a two-dimensional 3x4 integer array:

```
int[ , ] x = new int[3,4];
```

![[file-20250501031328466.jpg]]

- Arrays can have any number of dimensions, but keep in mind that arrays with more than three dimensions are harder to manage.

- A **multidimensional array** (int[,]) is a single block of memory (essentially a matrix). It always has the same amount of columns for every row.

# Jagged Arrays

- A **jagged array** is an array whose elements are arrays. So it is basically an **array of arrays**.

- The following is a declaration of a single-dimensional array that has three elements, each of which is a single-dimensional array of integers:

```
int[ ][ ] jaggedArr = new int[3][ ];
```


Each dimension is an array, so you can also initialize the array upon declaration like this:

```
int[ ][ ] jaggedArr = new int[ ][ ] 
{
  new int[ ] {1,8,2,7,9},
  new int[ ] {2,4,6},
  new int[ ] {33,42}
};
```

- A **jagged array** is an array-of-arrays, so an int[ ][ ] is an array of int[ ], each of which can be of different lengths and occupy their own block in memory.

# Array Properties

- The Array class in C# provides various properties and methods to work with arrays. 

- For example, the **Length** and **Rank** properties return the number of elements and the number of dimensions of the array, respectively. You can access them using the dot syntax, just like any class members:

- There are a number of methods available for arrays. **Max** returns the largest value. **Min** returns the smallest value. **Sum** returns the sum of all elements.