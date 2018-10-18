**Create a new slice**

`var newSlice []int`

Used for package scope or to define the specific type of the slice.

`newSlice := []int{}`

used in block scope

`newSlice := make([]int, 10, 10)`

The built-in function `make` allows to create slices with a specific length and capacity, the length size can't be higher than the capacity. 

**Append**

`newSlice = append(newSlice, 10,20,10)`

Append allows to add, remove or to manipulate the slice.

**Delete all values**

`newSlice = append[:0]`

This will delete evething because it creates a new underlying array with no values of the current array underlay

