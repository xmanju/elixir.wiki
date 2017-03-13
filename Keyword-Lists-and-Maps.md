**A Keyword List is a List of Tuples where the first item of each Tuple is an Atom:**

`first = [{:first_name, "Philip"}, {:last_name, "Brown"}]`

OR

`second = [first_name: "Philip", last_name: "Brown"]`

`first[:first_name]` #"Philip"
 
`length(first)` #2

**What are Keyword Lists used for?**

Keyword Lists have a couple of special characteristics that make them different from other types:

* Keys must be atoms
* Keys are ordered, as specified by the developer
* Keys can be given more than once
* Keyword Lists are usually used for passing the arguments to a function or for passing options.

**What are Maps?**

Maps are used to store key / value associations in Elixir. The main differences between a Map and a Keyword List is that Maps are not ordered and you can use any type for the key.

To create a new Map you would use the %{} syntax:

`map = %{:first_name => "Philip", :last_name => "Brown"}`

You don’t have to use Atoms for the keys when defining a Map:

`map = %{"first_name" => "Philip", "last_name" => "Brown"}`

But if the keys are Atoms, you can use the Keyword List syntax from earlier:

`map = %{first_name: "Philip", last_name: "Brown"}` #map.first_name --> "Philip"

**The Map module**

`Map.equal?(%{hello: "world"}, %{world: "hello"})` # false

`Map.merge(%{a: 1, b: 2}, %{a: 3, d: 4})` # %{a: 3, b: 2, d: 4}`

The pop function finds and removes all values associated with the given key:

`Map.pop(%{a: 1}, :a)` # {1, %{}}


