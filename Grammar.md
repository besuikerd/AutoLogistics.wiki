##Grammar

```
Program= Statement*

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
ItemRef = "<" Identifier ":" Idenfitier (":" Integer)? ">"
ItemFilter = Referrable "@" (ListExp | Referrable)
```

### Binary Operands

| Level | Operands          |
|-------|-------------------|
| 10    | `>>`              |