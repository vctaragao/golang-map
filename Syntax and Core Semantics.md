# Syntax and Core Semantics

Related: [[Golang Expert Map]], [[Types and Interfaces]], [[Memory and Performance]]

## Mastery Areas

-  ~~Variables, constants, zero values, short declarations~~
- ~~Control flow, `defer`, `panic`, `recover`~~
- Functions, multiple returns, named returns
- Packages, visibility rules, initialization behavior
- Value semantics vs pointer semantics
- Slices, maps, arrays, strings, and runes

## You Should Be Able To

- Predict how values are copied and shared.
- Explain when to use pointers and when not to.
- Avoid common slice and map mistakes.
- Use `defer` safely and understand its cost and timing.

## To do

- [ ] Complete the official Go Tour from start to finish.
- [ ] Write small examples for arrays, slices, maps, strings, and runes.
- [ ] Build one CLI program that uses functions, structs, maps, slices, and file I/O.
- [ ] Write examples that compare passing values vs pointers and explain the result in your own words.
- [ ] Create a note with the rules for `defer`, `panic`, `recover`, and package visibility.

## Real Life Project

Build a local expense tracker CLI that stores expenses in JSON files, supports add/list/filter commands, and exercises structs, slices, maps, file I/O, pointers, and package organization.

## References

- Official Tour: https://go.dev/tour/
- Effective Go: https://go.dev/doc/effective_go
- Language Specification: https://go.dev/ref/spec
- Go blog, slices internals: https://go.dev/blog/slices-intro
- Book: _The Go Programming Language_ by Alan A. A. Donovan and Brian W. Kernighan

## Article

### Introduction
This article is about the Basic Syntax and Core Semantics of the Golang Language here we will cover:

- Variables, constants, zero values, short declarations
- Control flow, `defer`, `panic`, `recover`
- Functions, multiple returns, named returns
- Packages, visibility rules, initialization behavior
- Value semantics vs pointer semantics
- Slices, maps, arrays, strings, and runes

### Variables

Variables in Golang are defined in a short form or a long form.

**Short Variable Declaration**
```go
a := 10
```

In the short form we do two operations at once: declaration and assignment without us needing to specify the type of the variable during the declaration.

So in the previous example we are declaring the variable `a` and assigning the value 10 to it all in the same step. That's basically what is the `:=` telling the compiler: Declare (:) + Assign (=)

The compiler determines the type automatically because the compiler infers the type from the expression on the right-hand side of the assignment operator

The following use is invalid since there is nothing on right hand side of the Short Form Variable Declaration
```go
a := 
```

> One caveat of the use of Short Form Declaration is that it can only be used inside function bodies. So, if you are trying to define a global variable, for example, you'll need to create it using the Long Form

One common issue that appears while using the Short Form Declaration is that it requires that at least one of the variables being declared (at the left-hand side) needs to be a new variable. So this code would fail:
```go
a, b := 10, 20

// can't do that since there are no new variables on the left side
// but a could reassigned with a = 30
a := 30

// This works since c is a new variable, then a will be reassigned
a, c := 30, 40
```


**Long Form:**
In the long form we use the keyword `var` to specify that we are defining a variable followed by its name and, optionally its type. So the two following examples are equivalent
```go
var a = 10
var a int = 10
```

 In this format we are still declaring and doing the assignment in the same step, but we are doing the declaration step explicitly.

The assignment of a value is not required so the following is a valid use:
```go
var a int
```

In this format the `a` variable receives its **zero value** (a topic that will be covered later)

###### Group Declaration
```go
var (
	a = 10
	b int = 10
)
```

In this format we get a shorthand so we don't have the need to write `var` for every line

###### Multiple Declaration
```go
// These are all equivalent
var a, b = 10, 20
var a, b int = 10, 20
a, b :=  10, 20
```

We can also define more them just one variable in one line, these will be a patter very commonly used when we start returning errors from functions in the future.

### Constants

Constants in Golang are compile time values that are not stored (they don't have an address that stores the value like a variable), they can't, for example, be referenced with `&`. 

```go
const a = 10
```

The above format of constant declaration creates an *Untyped Constant*, that means that the compiler doesn't define its type so the value of `a` can be assigned to any place that expects a number like an int, a float32/float64, a rune, a byte, etc.

If we define the type explicitly
```go
const a int = 10
```

Then we will only be able to pass the constant `a` into places that expect to receive specifically an int.

>They don't have a short hand format. The `const` keyword is always required.  But like the variables the compiler can infer its type by the value in the right-hand side of the assignment expression. And, they can be defined globally or in the scope of a function.
###### Compile Time Values

Since they are compile time values the compiler will fill the places that they are used in the code base with their actual values, so for that process to work, the right-hand side value for the assignment expression of a constant needs to be a [*constant expression*](https://go.dev/ref/spec#Constant_expressions).

That means that the final value that a constant will receive needs to be able to be known at compile time, for example:
```go
// Compiler can do this operation so the final value 50 is known at compile time
const a = 10 * 5

// The compiler doesn't know what is the value returned from a function 
// at compile time, so this will not be allowed by the compiler
const b = time.Now()
```

Another restriction, now for the types that a constant can have. They can only be basic types:  `boolean|int|float|rune|complex|string`. You can't have a slice, map, or struct  as a const since those are *composite types*  not *constant expressions*. A composite type produces an addressable value built at runtime that lives in the memory of the program.

##### Group Declaration

Like the variables we can use a group format for declaration so that we don't need to repeat the `const` keyword every time.

```go
const (
	a = 10
	b int = 20
)
```

Constant group declaration has a peculiar characteristic to it. They replicate the type/value defined into all the constants defined after it.

So defining:
```go
const (
	a int = 10
	b
	c
)
```

The consts `b` and `c` will both have the type `int` and value 10.

##### Iota
`iota` is a keyword of Golang that basically keeps a compile time value that represents each line index starting at the first line of a `const` block. It's very common to use it with constants to give it Enum like format
```go
const (
    Sunday = iota // 0
    Monday        // 1
    Tuesday       // 2
)
```

By the const group definition replication that we saw earlier that's the same as:

```go
const (
    Sunday  = iota // 0
    Monday  = iota // 1
    Tuesday = iota // 2
)
```

Behind the scenes it's like we defined the const group in this format

```go
const (
    Sunday  = 0
    Monday  = 1
    Tuesday = 2
)
```

Remember that, since we didn't specify the type all of these constants are *Untyped Constants*. We could do the following to force a type using `iota`

```go
const (
	Sunday int = iota
	Monday  
	Tuesday 
)
```

The `iota` behavior is applied only until we define a constant with a specific value, so if we do this:

```go
const (
	Sunday int = iota
	Monday  
	Tuesday 
	Wednesday = 10 
	Thursday 
	Friday 
)
```

The constants Thursday and Friday will not receive the iota values. They will receive the value 10.

But one point to emphasize is that, like said in the beginning, iota keeps track of what line it's in its const block starting by the first line, so it will fill the values if you start using it again

```go
const (
	Sunday int = iota
	Monday  
	Tuesday 
	Wednesday = 10 
	Thursday 
	Friday 
	Saturday = iota // 6
)
```

Saturday will receive the value 6, even though Wednesday until Friday received the value 10.


### Zero Values

Zero values are basically how Golang calls the default values that it gives to a variable of given type when they are declared but not assigned any values, that goes for anywhere that a variable might be defined (in a func or in a struct for example)

Here is a list of zero values
- Boolean: false
- int: 0
- float: 0.0
- complex: 0+0i
- rune (int32 under the hood): 0
- byte (uint8 under the hood): 0
- string: ""
- map: nil
- slice: nil
- pointer: nil
- function: nil
- channel: nil
- interface: nil
- array: items in the array with zero value of the given type of the array
- struct: every field of the struct is set to its zero value given its type

> value types are neve nil


## Control flow

### Defer

In Go whenever a function ends it can have a chain of functions that can be called before the return statement, that chain of functions is created using the `defer` keyword

So let's say that we had a code like this:
```go
func a(){
	fmt.Println("Called a")
}

func b(){
	fmt.Println("Called b")
}

func c() int{
	// pretty big function body that gets altered often
	return 10
}

func main(){
	fmt.Printf("c return: %d", c())
}
```

And we wanted that before the function `c` return statement we would always run the functions `a` and `b` but we wanted to make sure that they would always be run as the last functions being called inside C

We wouldn't want something like this:

```go
func a(){
	fmt.Println("Called a")
}

func b(){
	fmt.Println("Called b")
}

func c() int{
	// pretty big function body that gets altered often
	a()
	b()
	d() // some other function being called after a and b
	return 10
}

func main(){
	fmt.Printf("c return: %d", c())
}
```

The tool that Go gives us to deal with this need is the `defer`keyword:

```go
func a(){
	fmt.Println("Called a")
}

func b(){
	fmt.Println("Called b")
}

func c() int{
	// pretty big function body that gets altered often
	defer a()
	defer b()
	d() // some other function being called after a and b
	return 10
}

func main(){
	fmt.Printf("c return: %d", c())
}
```

By using it the compiler will create this queue of last to execute functions, they would not be called directly in the line that defer is being defined. This way we can be certain that a given piece of code would run last before the return statement.

The queue is a LIFO Queue (Last In - First Out) which means that the last function passed to the defer keyword will be the first function called during the tear-down of the current function scope, before the return actually happens.

The most common use cases of the `defer` keyword is to close something that should not remain open after it being used:
- IO Reader
- External Connection (DB, Broker, Cache, etc.)
- A context that was created and should be canceled 

Usually a project will initialize a lot of things of this nature and is common to forget to close or tear them down at the end of their scope of use. The `defer` keyword facilitates that by making able to keep the initialization and tear-down responsibility close together.

So right after you create an instance of a resource that should be closed we can call defer passing the close function, and be sure that the closing behaviour will happen as expected.

```go
func main(){
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()
	// huge main function that should run in 10s
	somefunction(ctx)
	somefunction2(ctx)
	somefunction3(ctx)
}
```


We can also pass an anonymous function to `defer`:
```go
func main(){
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer func(){
		fmt.Println("calling from defer flow")
		cancel()	
	}()
}
```

##### Defer with parameters

It's possible to pass parameters for the function being passed into `defer`, but there is one caveat: The parameter will be evaluated at the time that the function is passed into defer even though the function call will be deferred.

So by doing something like:

```go
func main(){
	i := 0
	defer fmt.Println(i) // i is evaluated as 0
	i++
	fmt.Println(i) // i is evaluated as 1
}
```


If you need to defer a function but pass to its parameters the final value of some resource that you handle afterwards you can use the anonymous function approach:

```go
func main(){
	i := 0
	defer func(){
		fmt.Println(i) // i is evaluated as 1
	}() // note that i is not passed as a parameter
	i++
	fmt.Println(i) // i is evaluated as 1
}
```
By using an anonymous function we create a closure that keeps access to the current memory scope and references, so when we do `fmt.Println(i)` inside of the deferred closure it can access the current value of `i`.

But, again if, even by using a closure, we pass `i` as a parameter to the closure it will be evaluated at the defer definition step

```go
func main(){
	i := 0
	defer func(j int){
		fmt.Println(j) // j is 0 since it's the argument received by the i param
	}(i) // i is evaluated as 0
	i++
	fmt.Println(i) // i is evaluated as 1
}
```

##### Panic

Panic behavior in the Go language will be covered in the next section but, it's worth noting that `defer` functions are still called in the case of the current scope function panics.
### Panic/Recover

Panic in Golang is somewhat the "equivalent" of an exception being thrown in other languages.

Similarities:
- Can be "thrown" by calling `panic(v any)`
- It stops the normal flow of the program and unwinds the call stack, running the cleanup — in Go that means calling the `defer`red functions.
- It can be caught via the `recover()` function inside a defer function.

Differences:
- It's not the main error handling approach in go, we have the type error for it that should be returned by a function call that might have an expected error
- It can't be "caught" by `recover()`  by type, `recover()` return the value passed into the `panic(v any)` call as an `any` type, the caller of `recover()` that must handle it.
- `recover()` only works inside a defer function you can't call it anywhere like a try/catch block
- If not caught it will reach the top of stack and kill the program/process taking down all the goroutines attached to it
- `recover()` only catches panics in its own goroutine, you can't catch a panic that comes from another

It can be triggered by some invalid states in the language:
- Nil pointer dereference — reading/writing through a nil pointer
- Index out of range — slice/array/string index beyond len
- Slice bounds out of range — e.g. s[2:1] or a slice expression past cap
- Assignment to entry in nil map — writing to a nil map (reading is fine)
- Integer divide by zero
- Failed type assertion without the comma-ok form — x.(T) when x doesn't hold T
- Closing a closed channel, or sending on a closed channel
- Negative or too-large argument to make/len
- Calling a nil function value

> **The rule of thumb is**: use panic only where your program really reaches a state where it can't technically continue without great consequence, a state almost irrevocable. The `recover()` function will be commonly used in long living programs that need to recover from a goroutine panicing to avoid crashing the whole program, so it can still receive other requests for example

```go
func (p *Pool) worker(jobs <-chan Job) {
    for job := range jobs {
        func() {
            defer func() {
                if r := recover(); r != nil {
                    log.Printf("job %s panicked: %v", job.ID, r)
                    // goroutine survives, loop continues to next job
                }
            }()
            job.Run() // may panic on a bug; we don't want the whole pool to die
        }()
    }
}
```

The panic in golang can re-panic so you can call `panic()`  inside a recover function passing the value that was recovered if it's not the value that you would like to handle at this level

```go
func Parse(input string) (ast *Node, err error) {
    defer func() {
        if r := recover(); r != nil {
            if pe, ok := r.(*parseError); ok {
                err = pe  // expected internal panic → normal error
            } else {
                panic(r)  // unknown panic (real bug) → re-panic, don't swallow
            }
        }
    }()
    return parseProgram(input), nil // parseProgram panics(&parseError{...}) deep inside
}
```

> As you can see by the code examples calling `recover()` can return `nil` in the case that's been called but no panic has happened. That's what makes it safe to use since it can be easily checked whether a panic has happened or not

> Another key point is that the `recover()` must be called by the defer function directly so that it can have access to the panic, if the recover function is wrapped in another function that is being called by the defer function the `recover()` will return `nil`

It will work:

```go
func safe() {
    defer func() {
        if r := recover(); r != nil {   // called directly by the deferred func
            fmt.Println("recovered:", r)
        }
    }()
    panic("boom")
}
```

```go
func tryRecover() {
    if r := recover(); r != nil {
        fmt.Println("recovered:", r)
    }
}

func works() {
    defer tryRecover()   // tryRecover IS the deferred function → recover() is direct
    panic("boom")
}
```

Won't work:
```go
func tryRecover() {
    if r := recover(); r != nil {       // one call-frame too deep
        fmt.Println("recovered:", r)
    }
}

func broken() {
    defer func() {
        tryRecover()   // recover() here is NOT called directly by the deferred func
    }()
    panic("boom")
}
```

### Functions

Functions in Golang are a block of scoped code that work similar to other languages. A function is defined starting by the keyword: `func` followed by the function name, typed parameters and return type or values. If the function doesn't define its return types/values it's assumed that the function doesn't return anything.

They are first class citizens, which means, they can be used like other values:
- Passed as arguments to functions
- Returned as values from other functions
- Create a function type from it
- Assigned to variables
- Stored in data structures
- Compared to nil

```go
func sum(a int, b int) int {
	return a + b
}
```

```go
// defining a custom function type
type sumFunc func(a int, b int) int

func sum(a int, b int) int {
	return a + b
}

// Using the typed function as the parameter type
// You could also define the param type directly with func(a int, b int) int
func handleSum(a int, b int, sumFn sumFunc) int {
	return sumFn(a, b)
}


func main() {
	// assigning the function to a variable
	sumFnVar := sum

	_ = handleSum(10, 10, sumFnVar)	// you could also just pass sum directly into the function argument
}
```

#### Multiple Returns

Functions in golang like a few subset of languages can return more than one value. This can be achieved by specifying more than one return type or value by wrapping them in (). Then you can use them in the `return` statement, by separating them by commas.

```go
func sumAndSub(a int, b int) (int, int){
	return a + b, a - b
}
```

There is no limit for the amount of returns that a function can have
#### Named Returns

Named returns refers to one characteristic of Golang that you can define the names of your return values and you can access/modify them directly and at the end you can do what's called a naked return where you don't specify what is being returned by using the `return` statement, you just use it without passing anything to it.

```go
func sumAndSub(a int, b int) (sum int, sub int){
	sum = a + b
	sub = a - b
	return
}
```

##### Working with defer
(ToDo)
#### Parameters

Function parameters can be of two patterns: regular parameters and variadic parameters.

**Regular Parameters (values or pointers)**

Regular parameters are what we are used to, the only extra information that golang gives us as an option is that if we are defining a sequence of parameters that have the same type we can define the type only at last parameter of this type.
```go
func sum(a, b int) int {
	return a + b
}
```

```go
func sum(a, b *int) int {
	return *a + *b
}
```

**Variadic parameters**

Variadic parameters can be used only at last in the function parameters definition, because they basically take all the remaining arguments and store them in a slice parameter to be used in the scope of the function
```go
func sum(values ...int) int {
	total := 0
	for _, v := range values {
		total += v
	}

	return total
}
```

#### Closures
(ToDo)



