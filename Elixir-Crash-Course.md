* [1 Elixir Crash Course](#elixir-crash-course)
  * [1.1 Atoms](#atoms)
  * [1.2 Access Project Configuration](#access-project-configuration)
  * [1.3 Arithmetic Operators as Lambda Functions](#arithmetic-operators-as-lambda-functions)
  * [1.4 Single Line, Multiple Declarations](#single-line-multiple-declarations)
  * [1.5 Exchanging Two Variables Values](#exchanging-two-variables-values)
  * [1.6 System Commands](#system-commands)
  * [1.7 Shortcut to Self in Module](#shortcut-to-self-in-module)
  * [1.8 Float to Binary (Required Decimal Precision)](#float-to-binary-required-decimal-precision)
* [2 Control Flow](#control-flow)
  * [2.1 `With` Statement](#with-statement)
* [3 since 2 <- 3 + 1 is not a match, the result of 3 + 1 is returned.](#since-2---3--1-is-not-a-match-the-result-of-3--1-is-returned)
  * [3.1 Ternary Alternative](#ternary-alternative)
  * [3.2 Guard Clauses, Macros](#guard-clauses-macros)
  * [3.3 More About Guards](#more-about-guards)
* [4 Comprehensions](#comprehensions)
  * [4.1 String Presence](#string-presence)
  * [4.2 String Concatenation](#string-concatenation)
  * [4.3 Advanced Comprehension](#advanced-comprehension)
  * [4.4 Data Comprehension](#data-comprehension)
* [5 Maps](#maps)
  * [5.1 Filtering with Match](#filtering-with-match)
  * [5.2 Extracting Keys from Maps](#extracting-keys-from-maps)
  * [5.3 Replacing a Key in a Map](#replacing-a-key-in-a-map)
  * [5.4 Merging Two Maps](#merging-two-maps)
* [6 Data Structures](#data-structures)
  * [6.1 Protocols](#protocols)
  * [6.2 Structs](#structs)
  * [6.3 Processes](#processes)
* [7 Pattern Matching](#pattern-matching)
  * [7.1 Binary Pattern Matching](#binary-pattern-matching)
  * [7.2 Match vs. Restructure](#match-vs-restructure)
  * [7.3 Lists](#lists)
  * [7.4 Compile Time Search Patterns (over Strings or Binaries)](#compile-time-search-patterns-over-strings-or-binaries)
  * [7.5 Empty Map Pattern](#empty-map-pattern)
* [8 GenServer](#genserver)
  * [8.1 Elixir & Parallel Processing](#elixir--parallel-processing)

##### Atoms
- `Atoms` are **not** garbage collected.
- Have a fixed number of `Atoms` if they are needed.
- You can use the . to retrieve the data from the key (instead of [‘key’])

##### Access Project Configuration
In Ruby/Rails we often use `APP_CONFIG[‘some_setting_name']`  in order to access our environment variables.
In Elixir, we can access the Elixir project information with:

```elixir
Mix.Project.config[:version] # version number
Mix.Project.config[:app] # app name
```

##### Arithmetic Operators as Lambda Functions
In Elixir **every operator is a macro**. So, we can use them as lambda functions.
```elixir
iex> Enum.reduce([1,2,3], 0, &+/2)
6
iex> Enum.reduce([1,2,3], 0, &*/2)
0
iex> Enum.reduce([1,2,3], 3, &*/2)
18
iex> Enum.reduce([1,2,3], 3, &-/2)
-1
iex> Enum.reduce([1,2,3], 3, &//2)
0.5
```

##### Single Line, Multiple Declarations
```elixir
alias Hello.{One, Two, Three}
# identical to:
alias Hello.One
alias Hello.Two
alias Hello.Three
```

```elixir
iex(1)> x=y=z=1
1
iex(2)> x
1
iex(3)> y
1
iex(4)> z
1
```

##### Exchanging Two Variables Values
```elixir
iex(1)> x = 1
1
iex(2)> y = 10
10
iex(3)> { x, y } = { y, x }
{ 10, 1 }
iex(4)> x
10
iex(5)> y
1
```
##### System Commands
```elixir
iex> System.cmd "echo", ["hello"]
    {"hello\n", 0}
iex> System.cmd "echo", ["hello"],into: []
    {["hello\n"], 0}
```

If you want to write to a temporary directory:
```bash
$> export TMP="~/tmp"
```

and:

```elixir
iex> System.tmp_dir
```

It will return the directory set to `TMP`, `TEMP`, or `TMPDIR`.

##### Shortcut to Self in Module
```elixir
defmodule User.Authentication do
  defstruct[:key, :token]

  alias __MODULE__, as: Auth
  ...
end

# --- #

iex(1)> %User.Authentication{ key: "key", token: ".." }
%User.Authentication{ key: "key", token: ".." }
iex(2)> %Auth{ key: "key", token: ".." }
%User.Authentication{ key: "key", token: ".." }
```

##### Float to Binary (Required Decimal Precision)
```elixir
iex(1)> float = 3.4
3.4
iex(2)> to_string float
"3.4"
```
Stringifying a decimal removes precision, so:
```elixir
iex(1)> float = 3.4
3.4
iex(2)> float_string = inspect(float)
"3.4"
```
This does not actually perform a transformation, it just "reads" it. But:
```elixir
iex(1)> float = 3.4
3.4
iex(2)> :erlang.float_to_binary 3.4, decimals: 2
"3.40"
iex(3)> :erlang.float_to_binary 3.4, decimals: 5
"3.40000"
```
## Control Flow
##### `With` Statement
The `with` is used to chain a sequence of matches in order and return the result of do if all the clauses match. If one does not, **its** result is returned.
```elixir
iex(1)> with 1 <- 1 + 0,v
	           2 <- 1 + 1,
            do: IO.puts "all matched"
"all matched"

iex(2)> with 1 <- 1 + 0,
     	       2 <- 3 + 1,
            do: IO.puts "all matched"
4
## since 2 <- 3 + 1 is not a match, the result of 3 + 1 is returned.
```

##### Ternary Alternative
```elixir
"no" = if 1 == 0, do: "yes", else: "no"
```

##### Guard Clauses, Macros
`when` cannot accept functions that return a `boolean`:
```elixir
defmodule Hello do
  def hello(name,age) when is_kid(age) do
    IO.puts "Hello Kid #{name}"
  end

  def hello(name,age) when is_adult(age) do
    IO.puts "Hello Mister #{name}"
  end

  def is_kid age do
    age < 12
  end

  def is_adult age do
    age > 18
  end
end
```

This is important because functions **can be identically named** but pass a certain number of parameters or a certain format, so you may try to do something like this in order to modify what `hello` does.

We’d receive back:
```elixir
** (CompileError) hello.ex:2: cannot invoke local is_kid/1 inside guard
    hello.ex:2: (module)
```

We have to convert them to macros in order to get this functionality:
```elixir
defmodule Macros do
	defmacro is_kid age do
	  quote do: unquote(age) < 12
	end

  defmacro is_adult age do
    quote do: unquote(age) > 18
  end
end

defmodule Hello do
  import Macros

  def hello(name, age) when is_kid(age) do
    IO.puts "Hello Kid #{name}"
  end

  def hello(name, age) when is_adult(age) do
    IO.puts "Hello Mister #{name}"
  end

  def hello(name, age) do
    IO.puts "Hello Youth #{name}"
  end
end
```

In _Elixir 1.6_, you can establish a guard:
```elixir
defmodule Number.Guards do
  defguard is_three_or_five(number) when (number===3) or (number===5)
end
```

##### More About Guards
You can use multiple guards in the same clause. This avoids chaining together many boolean operators and being self-descriptive.
```elixir
def print_me(thing)
	when is_integer(thing)
  when is_float(thing)
  when is_nil(thing) do
 	  "I am a number"
end
```

## Comprehensions
##### String Presence
```elixir
iex> "blackode" =~ "kode"
true
iex> "blackode" =~ "medium"
false
iex> "blackode" =~ ""
true
```

##### String Concatenation
```elixir
iex(1)> string_1 = "barf"
"barf"
iex(2)> string_2 = "nuts"
"nuts"

# rubyish:
iex(3)> barfnuts = "#{string_1}#{string_2}"
"barfnuts"

# identical to:
iex(3)> barfnuts = string_1 <> string_2
"barfnuts"
```

##### Advanced Comprehension
```elixir
iex> for x <- IO.stream(:stido, :line),
  into: IO.stream(:stdio, :line),
  do: String.upcase(x)
mr. sandman, bring me a soup
MR. SANDMAN, BRING ME A SOUP
make sure that I do certainly poop
MAKE SURE THAT I DO CERTAINLY POOP
```

##### Data Comprehension
_General Usage_
```elixir
iex> for x <- [1, 2, 3, 4], do: x + 1
[2, 3, 4, 5]
```
_With Filters_
```elixir
iex> for x <- [1, 2, 3, 4], y <- [5, 6, 7, 8], rem(x * y, 2) == 1, do: { x, y, x * y }
[{1, 5, 5}, {1, 7, 7}, {3, 5, 15}, {3, 7, 21}]
```
where `rem(x * y, 2)` is behaving as the filter.

## Maps
##### Filtering with Match
```elixir
iex> users = %{ emma: "elixir", stefan: "elixir", kim: "java" }
```

```elixir
iex> Enum.filter(fn { _, lang } ->
    lang == "elixir"
  end
)
[emma: "elixir", stefan: "elixir"]
```

Or, use `match?` for a pattern-based approach:
```elixir
iex> Enum.filter(&match?({ _, "elixir" }, &1))
[emma: "elixir", stefan: "elixir"]
```

##### Extracting Keys from Maps
Let’s say there is some map:
```elixir
iex> user = %{ name: %{ first_name: "emma", last_name: "hyde" } }
```

Then we can extract the first name like so:
```elixir
iex> get_in user, [:name, :first_name]
```

But if there is a list of maps from which you need to extract `first_name` from each:
```elixir
iex> users = [
	%{ name: %{ first_name: "emma", last_name: "hyde" }},
	%{ name: %{ first_name: "stefan", last_name: "sahagian" }},
  %{ name: %{ first_name: "kim", last_name: "cabrera" }}
]
```
  we usually use `Enum` to access those iterative methods. However, we can achieve this particular use case with `Access.all()`:

```elixir
iex> get_in users, [Access.all(), :name, :first_name]
["emma", "stefan", "kim"]
```
We can also use the `Access.all()` with functions like `update_in`, `get_and_update_in`, etc..

##### Replacing a Key in a Map
```elixir
iex> user = %{ name: %{ first_name_1: "emma", last_name_1: "hyde" }}
iex> Map.new(details, fn
    { :first_name_1, first_name } -> { :first_name, first_name }
    { :last_name_1, last_name }   -> { :last_name, last_name }
    x -> x
  end
)
%{
```

```elixir
iex> hotel_bookings = [
  %{name: "John",     country: "usa",     booking_status: :success},
  %{name: "Hari",     country: "india",   booking_status: :fail},
  %{name: "Mahesh",   country: "austria", booking_status: :pending},
  %{name: "Ruchi",    country: "paris",   booking_status: :success},
  %{name: "Nitesh",   country: "malasia", booking_status: :success},
  %{name: "Manoj",    country: "japan",   booking_status: :fail},
  %{name: "Akhilesh", country: "china",   booking_status: :pending},
  %{name: "Rajesh",   country: "india",   booking_status: :fail},
  %{name: "Payal",    country: "london",  booking_status: :success},
  %{name: "Kumar",    country: "france",  booking_status: :fail}
]
```

```elixir
iex> Enum.group_by(
  hotel_bookings, # take hotel_bookings array
  &Map.get(&1, :booking_status), # map each booking by :booking_status
  &Map.get(&1, :name) # map each booking by :name under :booking_status
)

%{
  fail:    ["Hari", "Manoj", "Rajesh", "Kumar"],
  pending: ["Mahesh", "Akhilesh"],
  success: ["John", "Ruchi", "Nitesh", "Payal"]
}
```

##### Merging Two Maps
```elixir
iex(1)> user     = %{ name: "emma", publication: "medium", age: 27 }
iex(2)> location = %{ latitude: 38.8951, longitude: -77.0364 }
```
_Don't Do:_
`Enum.map/2 |> Enum.into/2 |> Map.merge/2`
```elixir
iex> location
     |> Enum.map(fn { :latitude, lat } -> { :lat, lat }
                    { :longitude, long } -> { :long, long }
     |> Enum.into(%{}) # as map gives keyword list
     |> Map.merge(user)
     end)
```
_Do:_
`Enum.into/3`
```elixir
iex> Enum.into(location, user, fn
    { :latitude, lat } -> { :lat, lat }
    { :longitude, long } -> { :long, long }
  end
)

```

## Data Structures
##### Protocols
A `Protocol`  is a way to dispatch to a particular implementation of a **function** based on the **type** of parameter.
The macros `defprotocol` and `defimpl` are used to define `Protocols` and `Protocol` implementations for different types:
```elixir
defprotocol Triple do
	def triple(input)
end

defimpl Triple, for: Integer do
	def triple(int) do
	  int * 3
	end
end

defimpl Triple, for: List do
	def triple(list) do
	  list ++ list ++ list
  end
end
```

##### Structs
You can define data constraints on a struct:
```elixir
# struct definition:
defmodule Employeee do
  @enforce_keys [:salary] # an employee must have a salary
  defstruct name: nil, salary: nil
end

# --- #

iex(1)> employee = %Employee{ name: "emma" } # error
iex(2)> employee = %Employee{ name: "stefan", salary: "999999" }
%Employee{ name: "stefan", salary: "999999" }
```

Note that `@enforce_keys` is a compile-time behavior (like TypeScript) and will not enforce this at runtime or on updates. These are unlike model validations and provide no object invalidation upon error.

##### Processes
We can extract process info:
```elixir
iex(1)> pid = spawn_link fn ->
    receive do :name ->
      IO.puts "barfnuts"
    end
  end
# PID<0.210.0>

iex(2)> Process.info.pid, :links
{ :links, [PID<0.85.0>]}

iex(3)> self
# PID<0.85.0>

iex(4)> Process.info pid
# Lots of process information prints
iex(5)> send self, :hello
iex(6)> send self, :hi

iex(7)> Process.info pid, :message_que_len
{ :message_que_len, 2 }

iex(8)> receive do (:hello -> "I GOT HELLO")
iex(9)> Process.info self, :message_que_len
{ :message_que_len, 1 }

iex(10)> receive do: (:hi -> "I GOT HI")
iex(11)> Process.info self, :message_que_len
{ :message_que_len, 0 }
```
## Pattern Matching
##### Binary Pattern Matching
```elixir
iex(1)> "user:" <> id = "user:"
"user:"
iex(2)> id
""
iex(3)> "user:" <> id = "user:123"
"user:123"
iex(4)> id
"123"
iex(5)> "user:" <> id = "user"
** (MatchError) no match of right hand side value: "user"
```

So, instead of:
```elixir
iex(1)> value = "$34.56"
		          |> String.split("$") # splits string on $ into a list ["", "34.56"]
		          |> tl # returns the tail of a list ["34.56"]
		          |> List.first # "34.56"
		          |> String.to_float # 34.56
34.56
```

Do:
```elixir
iex(11)> "$" <> value = "$34.56"
"$34.56"
iex(12)> String.to_float value
34.56
```

#####  Match vs. Restructure
```elixir
iex(1)> [a,b,c]=[1,2,3,4]
** (MatchError) no match of right hand side value: [1, 2, 3, 4]
```

```elixir
iex(1)> destructure [a, b, c], [1, 2, 3, 4]
[1, 2, 3]
iex(2)> destructure [a, b, c], [1]
[1, nil, nil]
```

##### Lists
In pattern matching, we can use `[ head | tail ]  = [ $array ]`
We can use a similar principle to pick out more than just head and tail:
```elixir
iex(1)> [ first | [second | [third | [fourth | [_rest ]]]] = [1, 2, 3, 4, 5, 6, 7]
[1, 2, 3, 4, 5, 6, 7]
iex(2)> first
1
iex(3)> { second, third, fourth }
{2, 3, 4}
```
In this pattern we are essentially taking head and tail from each successive breakdown of the array.

##### Compile Time Search Patterns (over Strings or Binaries)

String operations can be slow. You can compile a pattern to a binary:

```elixir
iex(1)> pattern = :binary.compile_pattern "@"
{ :bm, Reference<0.1776527838.1813905411.150152> }
iex> [user, host] = String.split("emma@nullmailer.com", pattern)
["emma", "nullmailer.com"]
```

You could also provide a list of matching patterns:

```elixir
iex(1)> pattern = :binary.compile_pattern ["@", "."]
{ :bm, Reference<0.2376914551.3985768460.191946> }
iex(2)> [user, host, tld] = String.split("emma@nullmailer.com", pattern)
["emma", "nullmailer", "com"]
iex(3)> host
"nullmailer"
```
[More about Erlang's `compile_pattern` can be found here.](https://erlang.org/doc/man/binary.html#compile_pattern-1)

##### Empty Map Pattern
`%{}` will match any map (behaves as a wildcard). If you want an empty map specifically, check that `map == %{}` instead of pattern matching.

## GenServer
##### Elixir & Parallel Processing
![Enqueue/Dequeue](https://miro.medium.com/max/2354/1*XWkjpV7Kugdin6qUVboMBA.png)
Every GenServer instance can handle many asynchronous requests and spin up many parallel processes.
Let's establish a basic API.

```elixir
defmodule BatchQueue do
  def add(pid, item) do
  end

  def list(pid) do
  end

  def length(pid) do
  end

  def fetch(pid) do
  end
end
```

Two types of function calls:
1. _**casts**_: Functions that receive some command + data and do not expect a response.
1. _**calls**_: Functions that receive some command + data and return a response synchronously.

We will use `GenServer.cast` and `GenServer.call` to send and receive data to and from our API.

Conventionally, we send an atom for a single command without data, and a tuple (atom and data) for commands with data.

```elixir
defmodule BatchQueue do
  use GenServer

  def add(pid, item) do
    GenServer.cast pid, { :add, item }
  end

  def list(pid) do
    GenServer.call pid, :list
  end

  def length(pid) do
    GenServer.call pid, :length
  end

  def fetch(pid) do
    GenServer.call pid, :fetch
  end
end
```

This code cannot be compiled because the GenServer is never initialized.

```elixir
# pass in initial state of system - in our case, simply a queue
# a more complex app will have a more complex initialization
def init(queue) do
  { :ok, queue }
end

# public function to start server
# calls GenServer with name of module & state from init
def start_link do
  GenServer.start_link(__MODULE__, :queue.new)
```

Now we can compile.

```elixir
iex> { :ok, pid } = BatchQueue.start_link
{ :ok, PID<0.115.0> }
```

If we try to invoke our API functions, we receive:

```elixir
iex> BatchQueue.length(pid)
** (RuntimeError) attempted to call GenServer PID<0.115.0> but no handle_call/3 clause was provided
```

In order to serve the `cast` or `call` functions, we need to define some callbacks.
We need `handle_call/2` and `handle_call/3`, for successes & failures respectively.

```elixir
# accepts:
#   atom:   The request we sent (in this case a single atom)
#   _from:  A tuple indicating the PID of the sender and a unique identifier (we ignore this)
#   queue:  The GenServer system state (in this case the Erlang queue)

# pattern matches for :length command
def handle_call(:length, _from, queue) do
  # length operation does not modify the state

  # return :reply with the existing system state
  { :reply, :queue.len(queue), queue }
end
```

Now we should be able to successfully call our functions.

```elixir
iex(1)> { :ok, pid } = BatchQueue.start_link
{ :ok, PID<0.125.0> }
iex(2)> BatchQueue.length(pid)
0
```

Rest of the more interesting callbacks that we need:

```elixir
# accepts:
#   { :add, item }: command, data
#   queue:          current state of system

# pattern matches for :add command
def handle_cast({ :add, item }, queue) do
  { :noreply, :queue.in(item, queue) }
end

def handle_call(:list, _from, queue) do
  { :reply, :queue.to_list(queue), queue }
end

def handle_call(:fetch, _from, queue) do
  with {{ :value, item }, new_queue } <- :queue.out(queue) do
    { :reply, item, new_queue }
  else
    { :empty, _ } ->
      { :reply, :empty, queue }
  end
end

def handle_call(:length, _from, queue) do
  { :reply, :queue.len(queue), queue }
end
```

And in the shell:

```elixir
iex(1)> {:ok, pid} = BatchQueue.start_link
{ :ok, PID<0.124.0> }
iex(2)> BatchQueue.add(pid, "item-1")
:ok
iex(3)> BatchQueue.add(pid, "item-2")
:ok
iex(4)> BatchQueue.list(pid)
["item-1", "item-2"]
iex(5)> BatchQueue.fetch(pid)
"item-1"
iex(6)> BatchQueue.list(pid)
["item-2"]
iex(7)> BatchQueue.length(pid)
1
```

***

***
