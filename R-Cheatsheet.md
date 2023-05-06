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
- as.vector()
- as.matrix()
- as.data.frame()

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

# Subsets

```
# Select id, time, x1 variables
myvars <- c("id", "time", "x1")
newdata1 <- mydata[myvars]

# Another way
myvars <- paste("x", 1:2, sep="")
newdata2 <- mydata[myvars]

# Select 3rd to 4th elements of first row
newdata3 <- mydata[c(1,3:4)]

# Exclude id, time, x1 variables
myvars <- names(mydata) %in% c("id",
"time", "x1")
newdata4 <- mydata[!myvars]

# Exclude 3rd and 4th variables
newdata5 <- mydata[c(-3,-4)]

# Remove x2 y x1 variables
newdata1$id <- newdata1 $time <- NULL

# Subset function
newdata6 <- subset(mydata, x2 >= 4 | x1
<6, select=c(id, time))
```

# Dataframes

It's a matrix that can include data from different types-

```
d <- c(1,2,3,4)
e <- c("red", "white", "red", NA)
f <- c(TRUE,TRUE,TRUE,FALSE)

mydata <- data.frame(d,e,f)
names(mydata) <- c("ID","Color","Passed")

# See from 1 to 3 columns
mydata[1:3]

ID Color Passed
1 1 red TRUE
2 2 white TRUE
3 3 red TRUE
4 4 <NA> FALSE

# Columns ID and Age
mydata[c("ID","Color")] 

ID Color
1 1 red
2 2 white
3 3 red

# Show specific variable
mydata$Passed

[1] TRUE TRUE TRUE FALSE

# Merging two dataframes by ID
total <- merge(dataframeA,dataframeB,by="ID")

# Merging two dataframes by ID and Country
total <- merge(dataframeA,dataframeB,by=c("ID","Country"))
total <- rbind(dataframeA,dataframeB)
```

# Lists

```
w <- list(name="Spock", mynumbers=a,mymatrix=y, age=135.3)

# Example list containing two lists
v <- c(list1,list2)

# Select specific elements using [[]]
mylist[[2]] # second element in the list
mylist[["mynumbers"]] # by name
```

# Factors

```
# Variable gender with 20 "male" entries and 30 "female" entries
gender <- c(rep("male",20), rep("female",30))
gender <- factor(gender)

# Stores gender as 20 1s and 30 2s and associates 1=female, 2=male internally (alphabetically)
# R now treats gender as a nominal variable
summary(gender)

# Variable rating coded as "large", "medium","small'
rating <- ordered(rating)

# Recodes rating to 1,2,3 and associates 1=large, 2=medium, 3=small internally
# R now treats rating as ordinal
```

# Dates

```
today <- Sys.Date()

format(today, format="%B %d %Y")
[1] "march 04 2018"

# Convert string to date with format 'mm/dd/yyyy'
strDates <- c("01/05/1965", "08/16/1975")
dates <- as.Date(strDates, "%m/%d/%Y")

# Convert dates to strings
strDates <- as.character(dates)
```

# Data import

Common functions:
- getwd()
- setwd()
- dir()
- file.path()

Common parameters:
- stringAsFactors. Set FALSE in order to review data first
- colClasses. Example: `read.delim(path_file, stringsAsFactors = FALSE, colClasses = c("character","numeric", "character", "NULL", "NULL", "NULL"))`

## Plain text

```
setwd(getwd())
file_txt<- file.path("datasetS", "file.txt")
raw_data <- read.delim(file_txt, stringsAsFactors = FALSE)
str(raw_data)
```

## Plain text separated by tabs

```
setwd(getwd())
path_file <- file.path("datasetS", "file_tabs.txt")
raw_data <- read.table(path_file, stringsAsFactors = FALSE, header = TRUE, sep = "/")
str(raw_data)
```

## CSV

```
setwd(getwd())
path_file <- file.path("datasetS", "file.csv")
raw_data <- read.csv(path_file, stringsAsFactors = FALSE)
str(raw_data)
```

Usual error:
_Error in read.table(file = file, header = header, sep = sep, quote = quote, : more columns than column names_

This is because using different separator, such as ; instead of , or dot.

## Excel

```
library(readxl)
setwd(getwd())
path_file <- file.path("datasetS", "file.xlsx")
excel_sheets(path_file)
# or
sheet1 <- read_excel(path_file, sheet = 1)
sheetName <- read_excel(path_file, sheet = "name")
```

DON'T use gdata for excel files, as it's not very efficient and requires an additional driver.

## Json

```
library(jsonlite)
fromJSON("http://www.omdbapi.com/?apikey=ff21610b&i=tt0079945&r=json")
$Title
[1] "Star Trek: The Motion Picture"
$Year
[1] "1979"
$Rated
[1] "G"
$Released
[1] "08 Dec 1979"
```

## Databases

Requires DBIDriver:
`install.packages(“RMySQL”)`

```
library(DBI)
con <- dbConnect(RMySQL::MySQL(), dbase=“database_name”,host=“address.com”, port=3306, user=“Spock”, password=“1701-A”)
table_names <- dbListTables(con)
table <- dbReadTable(“Table1”)
result <- dbSendQuery(con, "SELECT * FROM table WHERE condicion > 1")
dbDisconnect(con)
```