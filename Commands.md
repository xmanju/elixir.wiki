`mix help compile.app` - to learn more about the supported options in def application

`iex -S mix` - Run application

`Application.start(:kv)` - Start speicification application (module)

`iex -S mix run --no-start` - We can pass an option to Mix to ask it to not start our application

`Application.stop(:kv)` - Stop application

`Application.stop(:logger)` - Stop logger application

`Application.ensure_all_started(:kv)` - Start the entire application including logger application

`iex> :observer.start` - A GUI should pop-up containing all sorts of information about our system, from general statistics to load charts as well as a list of all running processes and applications.

`PORT=4001 elixir --name manju2@127.0.0.1 -S mix penix.server` - Running node with a name and port
`mix deps.compile` - to compile dependencies