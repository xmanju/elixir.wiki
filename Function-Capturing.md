`fun = &(&1 + 1)`
The `&1` represents the first argument passed into the function. `&(&1+1)` above is exactly the same as `fn x -> x + 1` end. The syntax above is useful for short function definitions.

Another example
`fun = &(&1 + &2 + 1)` is same as

`fun.(1,3)` # 5

`fun = fn x,y -> x + y + 1 end` #

`fun.(2,3)` # 6




