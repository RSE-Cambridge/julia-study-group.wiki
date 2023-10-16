# Images will follow

# An introduction to Julia for the initiated

## Why I think Julia is worth learning

- Feels like a 21st century programming language
- Automatic Differentiation
- Multiple-dispatch is an extremely powerful abstraction
    - Two language problem, compiling for xPUs, quantum computers
- Reproducible, rich and (currently very) actively maintained ecosystem
    - Pkg.jl, GitHub organizations for topically similar packages
    - Easy access to bleeding edge algorithms and packages in ML, DEs, statistics, etc.
- Good tooling, encouraged by default
    - Documenter.jl, Test.jl, GitHub actions
    - Built-in introspection, reflection, and profiling

Other people seem to agree, e.g. [Julia for HEP (Springer 2023)](https://link.springer.com/article/10.1007/s41781-023-00104-x).

## What I had to learn to learn Julia

... coming from an ostensibly pure Python background.

- Live and breathe in the REPL
    - Workflow is unlike any other language I'd worked with (c.f. Lisp / Clojure)
    - Emphasis on interactive development
- _There should be nine-- and preferably ten --obvious ways to do it._
- Standard algorithms and for-loops are fast again
- Every function is effectively a template until you call it

## Setup recommendations

- Use the VSCode extension (seriously)
    - Setup threads
- Use [`juliaup` version manager](https://github.com/JuliaLang/juliaup)
- "Virtual environments" aren't quite the same as in e.g. Python
    - Downloaded packages are stored in `~/.julia`
    - Environments are namespaces of compatible versions
    - Packages used in development (i.e. dev deps) are your global env
    - Work on multiple distinct projects in the same env
    - Check things out in development mode

```julia
pkg> dev --local NameOfPackage
```

- Use the same environment until you _really need_ another one (e.g. incompatible deps, eye-watering compilation times)

### Home directory

```bash
> ls ~/.julia
artifacts/       clones/          compiled/        dev/             juliaup/         logs/            packages/        pluto_notebooks/ registries/      scratchspaces/
```

Notable directories:
- `artifacts`: downloaded compiled libraries, auxillary data, generated things, etc.
- `compiled`: shared object files that have been precompiled for packages
- `dev`: packages checked out for development

## First things to know

- Julia is optionally strongly typed (you'll see what I mean)
- Julia is garbage collected
- Julia compiles on first-call (related: world age in JIT, can occasionally be problematic)
- Column major, arrays start at 1

## The Julia Compiler and Runtime

![](./from_source_to_native.png)

- Image from Carsten Bauer

### Examining the translations

```julia
"""
    quadratic_solve(a, b, c)

Solve for the two roots of the quadratic equation ``ax^2 + bx + c`` using the quadratic formula.
"""
function quadratic_solve(a, b, c)
    Δ = b^2 - 4a * c
    root1 = (-b + Δ) / (2a)
    root2 = (-b - Δ) / (2a)
    return (root1, root2)
end

quadratic_solve(5.0, 3.0, -2.0)

Meta.parse("quadratic_solve(   5.0,          3.0, -2.0)")
Meta.@dump quadratic_solve(5.0, 3.0, -2.0)

@code_lowered quadratic_solve(5.0, 3.0, -2.0)
@code_warntype quadratic_solve(5.0, 3.0, -2.0)
@code_typed quadratic_solve(5.0, 3.0, -2.0)
@code_llvm debuginfo=:none quadratic_solve(5.0, 3.0, -2.0)
@code_native debuginfo=:none quadratic_solve(5.0, 3.0, -2.0)
```

## A whistle stop tour

```julia
println("Hello World")
@show "Hello World"
display("Hello World")
Base.show(stdout, "Hello World")
"Hello World"
```

Julia convention: function names are often just a lowercase name

```julia
function singleword(a)
    all(!isspace, strip(a))
end

function unless_the_function_has_a_long_name()
    @warn "Why did you call me?"
    throw("Not impemented")
end

singleword("Hello")
singleword("Hello World")
```

(Almost) everything is an expression
```julia
# last line of a function is returned
function foo()
    true
end

# last line of a block is returned
begin
    a = 1
    b = 2
    a + b
end

let a = 10.0
    a
end

# same applies to the blocks in control flow
x = if foo()
    1
else
    0
end

@show x
```

Julia is column major, indices start at `1` (optionally anything you like, e.g. [StarWarsArrays.jl](https://github.com/giordano/StarWarsArrays.jl))

```julia
matrix = rand(10_000, 10_000)

# function name convention: 
# if it modifies arguments, include a bang (!)
# arguments that are modified should be first
function loop_columns!(mat)
    for i in 1:size(mat, 2)
        for j in 1:size(mat, 1)
            mat[j, i] = 42
        end
    end
    mat
end

function loop_rows!(mat)
    for i in 1:size(mat, 1)
        for j in 1:size(mat, 2)
            mat[i, j] = 42
        end
    end
    mat
end

# run once to precompile
@time loop_columns!(matrix)
@time loop_rows!(matrix)

# run again to time invoke
# semi colon supresses output of that line in th REPL
@time loop_columns!(matrix) ;
@time loop_rows!(matrix) ;
```

Better benchmarking with BenchmarkTools.jl:

```julia
using BenchmarkTools

@benchmark loop_columns!($matrix)
@benchmark loop_rows!($matrix)
```

Broadcast mechanisms:
```julia
f(x) = sin(x)^2

data = collect(range(0.0, 5.0, 100))
map(f, data)
[f(i) for i in data]

f.(data) 

g = asin ∘ f
g.(data)
```

- Lazy evaluation, collection orientated in [Transducers.jl](https://github.com/JuliaFolds/Transducers.jl)

Julia is UTF-8, including for infix operations

```julia
a ⊗ b = kron(a, b)

γ = [1, 2, 3]
σ₂ = [4, 5, 6]

γ ⊗ σ₂'
```

Lots of linear algebra built in
```julia
A = [4 5; 2 1]
b = [-2, 1]

# solve A x = b for x
x = A \ b
```

Julia has useful macros
```julia
x = [1, 2, 7, 1, 7, 2, 3, 6, 1, 2, 3 ]

# time and some memory info (good for rough estimates)
@time x.^2

# view into a slice of memory (no copy)
@view x[4:8]

# turn off bounds checks for speed
function fill_zeros!(x)
    for i in eachindex(x)
        x[i] = 0
    end
end
fill_zeros!(x)

# for inlining of functions
@inline function inline_me(a, b)
    a^2 + b
end

# make everything a broadcast
x = collect(range(1, 10, 20))
@. x = x^2 - 12

# also worth mentioning
Threads.@threads
@simd
```

Julia lets you work on the AST to define your own macros

```julia
"""
    @simple_muladd expr

Substitutes top level multiplications and additions with `muladd` explicitly.

## Example

    @simple_muladd 5 * 2 + 1
"""
macro simple_muladd(expr)
    if (expr.args[1] == :+) && (expr.args[2].args[1] == :(*))
        x1 = expr.args[3]
        multiply = expr.args[2]
        x2 = multiply.args[2]
        x3 = multiply.args[3]
        quote
            muladd($(x2), $(x3), $(x1))
        end |> esc
    else
        expr
    end
end

a = 5
b = 7
c = 2

@simple_muladd a * b + c

function test1(a, b, c)
    @simple_muladd a * b + c
end

function test2(a, b, c)
    a * b + c
end

@code_native debuginfo=:none test1(a, b, c)
@code_native debuginfo=:none test2(a, b, c)

# annotate the type
A = Float64[ 
    1  3 ;
    4  5 
]
b = Float64[4, 3]
c = Float64[2, 1]

@code_native debuginfo=:none test1(A, b, c)
@code_native debuginfo=:none test2(A, b, c)
```

Iterators, generators, comprehensions, standard algorithms etc.

```julia
for (i, k) in enumerate("hello")
    @show i,k
end

generator = (i for i in "hello")

# make it stateful
itt = Iterators.Stateful(generator)

popfirst!(itt)

filter(>(0), -10:10)

sort(rand(10))
sort!

# inplace
x = rand(10)
```

Packages are capitalized camel case, and are easy to fetch
```julia-repl
pkg> add Tullio, Symbolics
```

- Project.toml: high-level, user-readable
- Manifest.toml: essentially only for machine reading, lock file (usually not checked to version control)

Fetched packages are easy to use:

```julia
using Tullio, Symbolics

@variables x[1:3, 1:3], y[1:3]

X = [x[i,j] for i in 1:3, j in 1:3]

@tullio z[i] := X[k, i] * y[k]

using Latexify
latexify(z)
```

$$
\left[
\begin{array}{c}
x_{1}ˏ_1 y_1 + x_{2}ˏ_1 y_2 + x_{3}ˏ_1 y_3 \\
x_{1}ˏ_2 y_1 + x_{2}ˏ_2 y_2 + x_{3}ˏ_2 y_3 \\
x_{1}ˏ_3 y_1 + x_{2}ˏ_3 y_2 + x_{3}ˏ_3 y_3 \\
\end{array}
\right]
$$

Good IO:
```julia
write("./testfile", "hello world, i am a testfile")

lines = readlines("./testfile")

handle = open("./testfile", "r")
close(handle)

function reader(io)
    "> " * read(io, String) * "\n - Reader"
end

data = open(reader, "./testfile", "r")

data = open("./testfile", "r") do io
    read(io, String)
end
```

Custom types, immutable by default

```julia
mutable struct MyDataType2
    a::Float64
    b::Int64
end

data1 = MyDataType2(1.0, 2)
data1
```

Mutability does not propagate in either direction:

```julia
struct MyImmutableType
    a::Float64
end

t1 = MyImmutableType(1.0)
t1.a = 2.0 # error

mutable struct MyMutableType
    a::MyImmutableType
    b::Float64
end

t2 = MyMutableType(t1, 2.0)
t2.b = 3.0
t2.a.a = 5.0 # error
t2.a = MyImmutableType(5.0)
t2

struct MyImmutableMutableType
    a::Vector{MyImmutableType}
    c::Float64
end

t3 = MyImmutableMutableType([t1], 2.0)
t3.a[1].a = 6.0 # error
t3.a[1] = MyImmutableType(6.0)
t3

t3.a = [MyImmutableType(7.0)]
```

- NB: mutable types are always heap allocated and GC-tracked


Add dispatches to existing functions

```julia
struct DualNumber <: AbstractFloat
    x::Float64
    ε::Float64
end

DualNumber(x) = DualNumber(x, zero(x))

# cannot overload functions unless imported or qualified
import Base: +, -, *, /

# summation rule
a::DualNumber + b::DualNumber = DualNumber(a.x + b.x, a.ε + b.ε)
a::DualNumber - b::DualNumber = DualNumber(a.x - b.x, a.ε - b.ε)

# product rule
a::DualNumber * b::DualNumber = DualNumber(a.x * b.x, (a.x * b.ε) + (a.ε * b.x) )


# quotient rule
a::DualNumber / b::DualNumber = 
    DualNumber(a.x / b.x, ( (b.x * a.ε) - (a.x * b.ε) ) / (b.x^2))

# conversion
Base.convert(::Type{<:DualNumber}, x::Real) = DualNumber(x)
Base.convert(::Type{<:DualNumber}, x::DualNumber) = x

# always promote to Dual
Base.promote_rule(::Type{<:DualNumber}, ::Type{<:Number}) = DualNumber

a = DualNumber(5)
a + a

b = DualNumber(5.0, 1.0)
b^2 + 5b - 3
```

## Julia's type system

As said, Julia is optionally strongly typed: to see what this means

```julia
function my_add(x, y)
    x + y
end

function my_add(x::AbstractString, y::AbstractString)
    x * y
end

@code_warntype my_add(1, 2)
@code_warntype my_add(1.0, 2)
@code_typed my_add(1f0, 2)
@code_typed my_add(1f0, 1.0)
@code_typed my_add("Hello", "World")

@code_typed my_add([1, 2, 3], [4, 5, 6])
@code_typed my_add((1, 2, 3), (4, 5, 6))
```

Generics and type parameters

```julia
function my_subtract(x::T, y::T) where {T}
    # wouldn't recommend doing it this way, better to use dispatches
    if T <: Real
        return x - y
    elseif T <: AbstractString
        return join(i for i in x if i ∉ y)
    end
    error("not implemented for type $T")
end

my_subtract(1, 2)
my_subtract("i am so unhappy", "un")
my_subtract(1.0 + im, 2.0 + im)

struct GenericDualNumber{T} <: Number
    x::T
    ε::T
end

GenericDualNumber(1, 2)
GenericDualNumber(1f0, 2f0)
GenericDualNumber("1", "2")
GenericDualNumber(GenericDualNumber(1.0, 2.0), GenericDualNumber(5.0, -2.0))
GenericDualNumber(1.0, 1)
```

Functions and anonymous functions as types:

```julia
function hello()
    return 2
end

typeof(hello)

typeof(() -> 2)

GenericDualNumber(hello, hello)

GenericDualNumber(() -> 2,  () -> 2) # error

k = () -> 2
GenericDualNumber(k, k)
```

## MPI and parallelization

```julia
a = rand(500_000)

for i in eachindex(a)
    a[i] = 2 * a[i]
end

@show Threads.nthreads()
@show Threads.threadpoolsize()
@show Threads.threadid()

# can multi thread by annotation
Threads.@threads for i in eachindex(a)
    a[i] = 2 * a[i]
end

function busywait(seconds)
    tstart = time_ns()
    while (time_ns() - tstart) / 1e9 < seconds
    end
end

# thread-local storage paradigm
storage = [zeros(1000) for _ in 1:Threads.nthreads()]
Threads.@threads for i in eachindex(first(storage))
    arr = storage[Threads.threadid()]
    # ...
end
```

- [Distributed computing (Julia Docs)](https://docs.julialang.org/en/v1/manual/distributed-computing/)

## FFI, working with C/Fortran code, and BinaryBuilder.jl

- [Calling C and Fortran Code (Julia Docs)](https://docs.julialang.org/en/v1/manual/calling-c-and-fortran-code/)
- [CxxWrap.jl](https://github.com/JuliaInterop/CxxWrap.jl) for Boost.Python style wrapping
- [BinaryBuilder.jl](https://binarybuilder.org/)

Compile C/C++/Fortran in RootFS containers to a common denominator glibc / musl or libfortran, with the tensor product of e.g. C++ String ABIs, for different architectures in a single script

- `@rpath` patching
- Undefined symbol checks
- Dependency checks

Adding the package then downloads compatible binaries automatically for use.

## Tooling

Tools I use daily:

- [Plots.jl](https://docs.juliaplots.org/latest/): high level plotting utilities for visualizing data, in particular with the Unicode backend

```julia
using Plots, UnicodePlots

plot(Plots.fakedata(50, 5), w = 3)

x = collect(range(0, 2π, 100))
y = @. sin(x)

UnicodePlots.lineplot(x, y, canvas = DotCanvas)
```

- [BenchmarkTools.jl](): benchmarking suite, examples above

- [Cthulhu.jl](): recursive `@code_*` tools
    - step info functions, drill down to find type instabilities, etc.
- [JuliaFormatter.jl](): code formatter
- [Revise.jl](): automatically loaded by the VSCode extension
- [FlameGraphs.jl](): for profiling

Other useful packages:

- [StaticArrays.jl](): like C++ `std::array`, fixed size arrays that live on the stack, but implement the full `AbstractArray` interface
    - small linear algebra routines are lightning fast
- [StructArrays.jl](): SoA
- [BangBang.jl](https://github.com/JuliaFolds/BangBang.jl): uniform interface for mutable and immutable datatypes

## Gotchas and things I don't like

![](./c++-julia-meme.png)

- Type stability is still a bit of a pain in big call stacks
- Error printing and stack traces can be atrocious
- Pre-compilation times are getting better, but are still wild and occasionally unpredictable
- Runtime is memory hungry
- GC can hamstring performance (especially with external dependencies), though 1.10 is already making this better with multi-threaded GC 
- Some edge-case & non-deterministic bugs that bit me

## References 

- [Julia Performance Tips (Julia Docs)](https://docs.julialang.org/en/v1/manual/performance-tips/)
- [Chris Rackauckas's blog](https://www.stochasticlifestyle.com/)