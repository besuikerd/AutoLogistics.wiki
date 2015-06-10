##Grammar

```
Program = List[Statement]

Statement = 
	Assignment |
	AssignField |
	AssignIndex |
	WhileStatement |
	ExpressionStatement

Assignment = Ident "=" Expression
AssignField = Referrable ("." Identifier)+ "=" Expression
AssignIndex = Referrable ("[" Expression "]")+ "=" Expression
WhileStatement = "while" "(" Expression ")" Statement
ExpressionStatement = Expression

Expression =
	IndexExp |
    Boolean |
    Null |
    IfElse |
    Application |
    ObjectField |
    Number |
    String |
    Lambda |
    ParensExp |
    ListExp|
    ObjectExp |
    BlockExp |
    Variable


IndexExp = (ObjectField | Referrable) "[" Expression "]"
Boolean = "true" | "false"
Null = "null"
IfElse = "if" "(" Expression ")" Expression ("else" Expression).?
Application = Applyable "(" (Expression ("," Expression)*)? ")"
ObjectField = Referrable ("." Identifier)+
String = "\""+"""([^"\p{Cntrl}\\]|\\[\\'"bfnrt]|\\u[a-fA-F0-9]{4})*+"""+"\""
Lambda = "\" Identifier* "->" Expression
ParensExp = "(" Expression ")"
ListExp = "[" (Expression ("," Expression)*)? "]"
ObjectExp = "{" (KeyValue (","? KeyValue)* )? "}"
BlockExp = "{" Statement* "}"
Variable = Identifier

BinaryExpression =
	Expression BinaryOperand Expression

Referrable = ParensExp | Variable
Applyable = Lambda | ObjectField | Referrable

KeyValue = Identifier = Expression

Number =
	Decimal |
	Integer
	

Decimal = "-?(\d+(\.\d*)?|\d*\.\d+)([eE][+-]?\d+)?[fFdD]?"
Integer = "-?\d+""

Identifier = "a..z,$,_" { "a..z,$,_,0..9,unicode character over 00C0" } 
```

Binary operators are parsed according to their precedence. These are the precedence levels of operators:

| Level | Operators         |
|-------|-------------------|
| 1     | `* / %`           |
| 2.    | `+ -`             |
| 3.    | `> < >= <= == !=` |
| 4.    | `&&`              |
| 5.    | `||`              |

##AutoLogistics-Specific additions to the grammar


###Expressions

```
Coordinate = "(" Expression "," Expression "," Expression ")"
RelativeCoordinate = "~" Coordinate
ItemRef = "<" Expression ":" Expression (":" Expression)? ">"
ItemFilter = Referrable "@" Expression
```

### Binary Operands

| Level | Operands          |
|-------|-------------------|
| 10    | `>>`              |


## Sample programs

### Simple loop

```
x = 5
while(x > 0){
	x = x - 1
	println("hello world")
}
```

Iterates 5 times and executes whatever is in the while block

Output
```
hello world
hello world
hello world
hello world
hello world
```

### Conditionals

```
outer = if(true){
  i = 1
  istring = if(i == 1) "one" else "not one"
  println(istring)
  21 + 21
}
println(outer)
```

Conditions are expressions. multiple statements can be executed in a conditional branch by using a block expression. The result the last statement is the result of the branch. Whenever there is no else and the condition is false, then the resulting if expression will be `null`

Output
```
one
42
```

### Lists

```
list = [1,{key = "value"},3,4,"five"]
i = 0
while(i < length(list)) {
  println(list[i])
  i = i + 1
}
list[42] = true
println(list[41])
println(list[42])
```

Lists are variable sized sequences of values. The elements of a list do not need to be of the same type. The length of a list can be queried with the `length` method. Elements of a list can be accessed by indexing. When indexing a list, make sure the index is lower than `length(list) - 1`, otherwise the program will crash. You can index a list beyond its current length. The indexes inbetween will be filled with null values

Output
```
1
{key = value}
3
4
five
null
true
```

### Objects

```
person = {
  name = "John"
  surname = "Doe"
  age = 22
}

println(person.name)
println(person["surname"])

ageKey = "age"
println(person[ageKey])
```

objects can be created with curly braces and key value pairs. Keys can be accessed either by referring to them with a dot, or indexing them with a string. 

Output
```
John
Doe
22
```

### Lambdas

Lambdas are expressions in the language. This means that they can be used anywhere you could use an expression. A lambda can be executed just like any other function.

```
increment = \x -> x + 1

x = increment(41)

println(x)
```

Output
```
42
```

Recursive lambdas are also possible:
```
  fac = \n -> if(n == 0) 1 else fac(n - 1) * n
  fac5 = fac(5)
  println(fac5)
```

Output
```
120
```

Since lambdas are expressions, they can also be passed as arguments
```
foreach = \list function -> {
  i = 0
  while(i < length(list)){
    function(list[i])
    i = i + 1
  }
}

foreach([1,2,3,4], println)

```
Output
```
1
2
3
4
```