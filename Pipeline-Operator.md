“The pipeline operator |> takes the result of the previous expression and feeds it to the next one as the first argument. The resulting code is clean, contains no temporary variables, and reads like the prose, top to bottom, left to right. Under the hood, this code is transformed at compile time to the staircased version. This is again possible because of Elixir’s macro system.

The pipeline operator highlights the power of functional programming. You treat functions as data transformations and then combine them in different ways to gain the desired effect.”

`
def process_xml(model, xml) do
  model
  |> update(xml)
  |> process_changes
  |> persist
end
`
Excerpt From: Saša Jurić. “Elixir in Action.” iBooks. 

