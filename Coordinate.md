# Description
Holds a set of coordinates. Functions as a mathematical vector.

# Operator overloads
- `Coordinate+Coordinate -> Coordinate` adds the sets element-wise 
- `Coordinate-Coordinate -> Coordinate` subtracts the sets element-wise
- `Coordinate*float -> Coordinate` multiplies both components by the `float`
- `Coordinate/float -> Coordinate` divides both components by the `float`

# Fields
- `x` - the x component
- `y` - the y component

# Methods
- `rounded()`  
  - returns: `Coordinate` a new set that has the original set's elements rounded to the nearest integer

- `dot(other: Coordinate)`  
Computes the dot product with `other` as if both were mathematical vectors
  - `other`: `Coordinate` the other set with which to calculate the dot product
  - returns: `Coordinate` the set

- `toDict()`  
Returns a dictionary 
```python
{
   "x":float|int,
   "y":float|int
}
```
where `"x"` and `"y"` values are the set's values
  - returns: `dict[str,float|int]`

- `toTuple()`
Returns a tuple containing the values of the coordinate
  - returns: `tuple(float|int, float|int)`

- `static fromDict()`
Creates a `Coordinate` from a dictionary that has an `"x"` and `"y"` member. (Both need to have the type `float|int`)
  - returns: `Coordinate` 

