# Help commands

- ?rnorm
- help.start()
- ?help.search
- help.search("normal")
- ?demo
  - demo(graphics)
  - demo(persp)
  - demo(lm.glm)
- help("if")

# Functions and objects

- `ls()` List existing objects
- `rm(foo)` Remove object
- `foo <- 5` Assign value to object
- `print(foo)` Print object
- `rnorm(n)` Generate random values
- `c(object, object)` Combine objects (generate vector)
- `cbind(object, object,...)` Combine objects adding them as columns. One row multiple columns
- `rbind(object, object,...)` Combine objects adding them as rows. Multiple rows, one column

Object attributes:
- mode() Basic type: logical, numeric, complex, character
- typeof()
- names()
- dim()
- dimnames()
- class() Class: logical, numeric, integer, double, character, complex, raw...
- length()

Difference between class and mode?
- Class similar to child class in inheritance
- Model similar to parent class in inheritance

Create a function:
```
myfunct <- function(arg1, arg2,...) {
  return(object)
}
```

Basic functions:
- mean() Returns the average
- sd() Returns standard deviation
- var() Returns the variance
- min()
- max()
- range()
- median()
- quantile()

# Data types

- numeric
- character
- complex
- logical

# Parsing objects and vectors

- as.numeric()
- as.character()
- as.integer()
- as.logical()
- as.complex()

# Vectors

Alternative to c(1, 2, 3, 4):
x <- 1:4

Access specific possitions:
Ex: a <- c(1, 2, 3, 4, 5, 6)
- a[2,] = 2
- a[c(2,4)] = 2 4

Assign names to columns:
```
theList <- c("ob1", "ob2", "ob3")
theNames <- c("Title1", "Title2", "Title3")
names(theList) <- theNames
```
Operations:
- `x + y` `x / y` ... will sum, rest, multiply or divide each element in x with the one in y in the same position
- `x > 2` will generate a vector with the result of comparing each element with 2
- log, exp, sin, cos, tan, sqrt
- max(), min(), range()
- length(), sum(), prod(), mean()...

# Matrix and Arrays

`theMatrix <- matrix(vector, nrow=4, ncol=c, byrow=FALSE, dimnames=list(char_vector_rownames, char_vector_colnames))`

Example:
```
cells <- c(1,26,24,68)
rnames <- c("R1", "R2")
cnames <- c("C1", "C2")
mymatrix <- matrix(cells, nrow=2, ncol=2,
 byrow=TRUE,
 dimnames=list(rnames, cnames))

mymatrix
C1 C2
R1 1 26
R2 24 68
```

Other example:
`x <- matrix(1:20, nrow=5, ncol=4)`

Access specific possitions:
- x[,4] = the 4th column as vector
- x[3,] = the 3rd row as vector
- x[2:4,1:3] = rows 2, 3 and 4 combined with cols 1, 2 and 3 as another matrix
- x[c(1,3:4)] = 3rd and 4th col elements from row 1
- x[c(-3,-4)] = everything unless 3rd and 4th elements

Subsets
- array[filter]. Example: 
