In addition to Clojure's built-in `nil?` function, Arcadia introduces `arcadia.core/null?` and `arcadia.core/null->nil`. These require some explanation beyond their docstrings.

C# supports operator overloading, the ability to modify the behavior of operators such as `==` depending on the _static_ types of the arguments. Crucially, this overload is _early bound_: it will only take effect if the overloaded types of the arguments are statically known. That is, the expression
```C#
x == y
```
may well evaluate to a different value depending on how `x` and `y` are type annotated, even for the same runtime values of `x` and `y`. In other words, it is an inherently static feature of C#, which presents some awkwardness for a dynamic language like Clojure.

Unity uses operator overloading to emulate the behavior of `null` for destroyed `UnityEngine.Object` instances. Say `x` is, in fact, a `GameObject` instance (a subclass of `UnityEngine.Object`):
```C#

```