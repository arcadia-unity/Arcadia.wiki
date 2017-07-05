## aa
## angle-axis
## column
## determinant
## euler
## euler-angles
## inverse
## m*
## matrix4x4
## nestl
## ortho
## perspective
## point-pivot
## put-column
## put-row
## q*
## qforward
## qlookat
## qq*
## qt
## qv*
## row
## to-angle-axis
## transpose
## trs
## v2
## v2-
## v2*
## v2+
## v2div
## v2scale

## v3
#### Syntax
`(v3)`  
`(v3 x)`  
`(v3 x y z)`

#### Arguments
* `x` `float` the `x` coordinate, or the value of all coordinates if `x` is the only argument
* `y` `float` the `y` coordinate
* `z` `float` the `z` coordinate

#### Description
Construct a [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html). Passing one argument constructs a vector where all coordinates are equal. Passing in three arguments is equivalent to the normal `Vector3` constructor except that higher order usage is possible.

#### Examples
```clojure
(v3)
;; #unity/Vector3 [1.0 1.0 1.0]
```

```clojure
;; move the default camera to (10, 0, 0)
(set! (.. UnityEngine.Camera/main transform position)
      (v3 10 0 0))
```

```clojure
;; make the default camera look straight up
(set! (.. UnityEngine.Camera/main transform forward)
      (v3 0 1 0))
```

```clojure
;; higher order usage also works
(apply v3 (range 3))
;; #unity/Vector3 [0.0 1.0 2.0]
(map v3 (range 3))
;; (#unity/Vector3 [0.0 0.0 0.0] #unity/Vector3 [1.0 1.0 1.0] #unity/Vector3 [2.0 2.0 2.0])
```

## v3-
#### Syntax
`(v3- & vs)`

#### Arguments
* `vs` one or more [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)s.

#### Description
Subtract [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html)s.

#### Examples

```clojure
(v3- (v3 4 5 6))
;; #unity/Vector3 [-4.0 -5.0 -6.0]
```


```clojure
(v3- (v3 4 5 6) (v3 1 2 3))
;; #unity/Vector3 [3.0 3.0 3.0]
```

```clojure
(v3- (v3 4 5 6) (v3 1 2 3) (v3 3))
;; #unity/Vector3 [0.0 0.0 0.0]
```

```clojure
(v3- (v3 4 5 6) (v3 1 2 3) (v3 3))
;; #unity/Vector3 [0.0 0.0 0.0]
```

## v3*
#### Syntax
`(v3* v x)`

#### Arguments
* `v` `Vector3` the vector to multiply
* `x` `float` the scalar to multiply

#### Description
Multiplies a vector's components by a scalar. Note that this is not variadic and that the vector must be the first argument.

#### Examples
```clojure
(v3* (v3 1 2 8) 2)
;; #unity/Vector3 [2.0 4.0 16.0]
```

## v3+
#### Syntax
`(v3+ & vs)`

#### Arguments
* `vs` zero or more [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)s

#### Description
Add vectors.

#### Examples

```clojure
(v3+)
;; #unity/Vector3 [0.0 0.0 0.0]
```

```clojure
(v3+ (v3 1 2 3))
;; #unity/Vector3 [1.0 2.0 3.0]
```

```clojure
(v3+ (v3 1 2 3) (v3 3 2 1))
;; #unity/Vector3 [4.0 4.0 4.0]
```

## v3div
#### Syntax
`(v3div v x)`  

#### Arguments
* `v` `Vector3` vector to divide
* `x` `float` scalar to divide by

#### Description
Divide a vector's components by a scalar. Not that this is not variadic and the first argument must be a vector.

#### Examples
```clojure
(v3div (v3 3) 2)
;; #unity/Vector3 [1.5 1.5 1.5]
```

```clojure
(v3div (v3 10) 0)
;; #unity/Vector3 [Infinity.0 Infinity.0 Infinity.0]
```

```clojure
(defn centroid [vs]
  (v3div (apply v3+ vs) (count vs)))

(centroid [(v3) (v3 10) (v3 8 10 6)])
;; #unity/Vector3 [6.333333 7.0 5.666667]
```

## v3scale
#### Syntax
`(v3scale a b)`  

#### Arguments
* `a` `Vector3` vector to scale
* `b` `Vector3` vector to scale

#### Description
Perform component-wise vector multiplication. Not that this is not variadic.

```clojure
(v3scale (v3 3) (v3 10))
;; #unity/Vector3 [30.0 30.0 30.0]
```

#### Examples

## v4
## v4-
## v4*
## v4+
## v4div
## v4scale