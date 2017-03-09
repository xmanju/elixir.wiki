Elixir is a dynamic programming language, which means you don't explicitly declare a variable or its type. Instead, the variable type is dtermined by whatever data it contains at the moment. In Elixir terms, assigment is called _binding_. When you initialise a variable with a value, the variable is bound to that value.
`monthly_salary = 10000`

Each expression in Elixir has a result. In the case of the `=` operator, the result is whatever is on the right side of the operator. After the expression is evaluated, the shell prints this result to the screen.

In Elixir, a variable name always starts with lowercase alphabetic charactor or an underscore.

`validate_variable_name`

`also_valid_1`

`validButNotRecommended`


As added syntactic sugar, variable names can end with the characters ? and !:

`valid_name?`
`also_ok!`

Excerpt From: Saša Jurić. “Elixir in Action.” iBooks. 

**Important**

Data in Elixir is immutable: its contents can't be changed. But variables can be rebound to a different value.

`montly_salary = 1000`

`montly_salary = 1100`

Rebiding does not mutate the existing memory location. It reserves new memomry and reassigns the symbolic name to the new location.

You should always be aware of the fact that data is immutable. Once a memory location is occupied with data, it can't be modified until its released. But variables can be rebound, which makes them point to a different memory location. 
**_Thus variables are mutable, whereas the data they point to is immutable_**