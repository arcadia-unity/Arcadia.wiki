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
#### Syntax
`(v2)`  
`(v2 x)`  
`(v2 x y z)`

#### Arguments
* `x` `float` the `x` coordinate, or the value of all coordinates if `x` is the only argument
* `y` `float` the `y` coordinate

#### Description
Construct a [Vector2][v2]. Passing one argument constructs a vector where all coordinates are equal. Passing in two arguments is equivalent to the normal `Vector2` constructor except that higher order usage is possible.

#### Examples
```clojure
(v2)
;; #unity/Vector2 [1.0 1.0]
```

```clojure
(v2 9)
;; #unity/Vector2 [9.0 9.0]
```

```clojure
(v2 9 8)
;; #unity/Vector2 [9.0 8.0]
```

```clojure
(apply v2 (range 2))
;; #unity/Vector2 [0.0 1.0]
```

```clojure
(map v2 (range 2))
;; (#unity/Vector2 [0.0 0.0] #unity/Vector2 [1.0 1.0])
```

## v2-
#### Syntax
`(v2- & vs)`

#### Arguments
* `vs` two or more [`Vector2`][v2]s.

#### Description
Subtract [Vector2][v2]s.

#### Examples
```clojure
(v2- (v2 2 3) (v2 4 5))
;; #unity/Vector2 [-2.0 -2.0]
```

```clojure
(v2- (v2 2 3) (v2 4 5) (v2 10))
;; #unity/Vector2 [-12.0 -12.0]
```

## v2*
#### Syntax
`(v2* v x)`

#### Arguments
* `v` [`Vector2`][v2] the vector to multiply
* `x` `float` the scalar to multiply

#### Description
Multiplies a [Vector2][v2]'s components by a scalar. Note that this is not variadic and that the vector must be the first argument.

#### Examples
```clojure
(v2* (v2 2 3) 8)
;; #unity/Vector2 [16.0 24.0]
```

## v2+
#### Syntax
`(v2+ & vs)`

#### Arguments
* `vs` zero or more [`Vector2`][v2]s

#### Description
Add vectors.

#### Examples
```clojure
(v2+)
;; #unity/Vector2 [0.0 0.0]
```

```clojure
(v2+ (v2 2 3))
;; #unity/Vector2 [2.0 3.0]
```

```clojure
(v2+ (v2 2 3) (v2 10))
;; #unity/Vector2 [12.0 13.0]
```

```clojure
(v2+ (v2 2 3) (v2 10) (v2 3 4))
;; #unity/Vector2 [15.0 17.0]
```

```clojure
(->> (range 20) (map v2) (reduce v2+))
;; #unity/Vector2 [190.0 190.0]
```

## v2div
#### Syntax
`(v2div v x)`  

#### Arguments
* `v` [`Vector2`][v2] vector to divide
* `x` `float` scalar to divide by

#### Description
Divide a [Vector2][v2]'s components by a scalar. Note that this is not variadic and the first argument must be a vector.

#### Examples
```clojure
(v2div (v2 2 4) 2)
;; #unity/Vector2 [1.0 2.0]
```

## v2scale
#### Syntax
`(v2scale a b)`  

#### Arguments
* `a` [`Vector2`][v2] vector to scale
* `b` [`Vector2`][v2] vector to scale

#### Description
Perform component-wise vector multiplication. Note that this is not variadic.

#### Examples
```clojure
(v2scale (v2 2 4) (v2 3 10))
;; #unity/Vector2 [6.0 40.0]
```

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
* `vs` one or more [`Vector3`][v3]s.

#### Description
Subtract [Vector3][v3]s.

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
Multiplies a [Vector3][v3]'s components by a scalar. Note that this is not variadic and that the vector must be the first argument.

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
Divide a vector's components by a scalar. Note that this is not variadic and the first argument must be a vector.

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
Perform component-wise vector multiplication. Note that this is not variadic.

#### Examples
```clojure
(v3scale (v3 3) (v3 10))
;; #unity/Vector3 [30.0 30.0 30.0]
```

## v4
#### Syntax
`(v4)`
`(v4 x)`
`(v4 x y z w)`

#### Arguments
* `x` `float` the `x` coordinate, or the value of all coordinates if `x` is the only argument
* `y` `float` the `y` coordinate
* `z` `float` the `z` coordinate
* `w` `float` the `w` coordinate

#### Description
Construct a [Vector4][v4]. Passing one argument constructs a vector where all coordinates are equal. Passing in four arguments is equivalent to the normal `Vector4` constructor except that higher order usage is possible.

Due to our current implementation, `Vector4`s will print out with their components in *alphabetical order* meaning the last component `w` will actually print *first*. This may be surprising if you are expecting the more traditional `x, y, z, w` component order.

#### Examples
```clojure
(v4)
;; #unity/Vector4 [1.0 1.0 1.0 1.0]
```

```clojure
(v4 1)
;; #unity/Vector4 [1.0 1.0 1.0 1.0]
```

```clojure
(v4 1 5 6 9)
;; #unity/Vector4 [9.0 1.0 5.0 6.0]
```

```clojure
(apply v4 (range 4))
;; #unity/Vector4 [3.0 0.0 1.0 2.0]
```

```clojure
(map v4 (range 4))
;; (#unity/Vector4 [0.0 0.0 0.0 0.0] #unity/Vector4 [1.0 1.0 1.0 1.0] #unity/Vector4 [2.0 2.0 2.0 2.0] #unity/Vector4 [3.0 3.0 3.0 3.0])
```

## v4-
#### Syntax
`(v4- & vs)`

#### Arguments
* `vs` two or more [`Vector4`][v4]s

#### Description
Subtract [Vector4][v4]s.

Due to our current implementation, `Vector4`s will print out with their components in *alphabetical order* meaning the last component `w` will actually print *first*. This may be surprising if you are expecting the more traditional `x, y, z, w` component order.

#### Examples
```clojure
(v4- (v4 1 2 3 4) (v4 9 8 7 6))
;; #unity/Vector4 [-2.0 -8.0 -6.0 -4.0]
```

```clojure
(v4- (v4 1 2 3 4) (v4 9 8 7 6) (v4 10))
;; #unity/Vector4 [-12.0 -18.0 -16.0 -14.0]
```

## v4*
#### Syntax
`(v4* v x)`

#### Arguments
* `v` [`Vector4`][v4] the vector to multiply
* `x` `float` the scalar to multiply

#### Description
Multiplies a [Vector4][v4]'s components by a scalar. Note that this is not variadic and that the vector must be the first argument.

Due to our current implementation, `Vector4`s will print out with their components in *alphabetical order* meaning the last component `w` will actually print *first*. This may be surprising if you are expecting the more traditional `x, y, z, w` component order.

#### Examples
```clojure
(v4* (v4 1 2 3 4) 10)
;; #unity/Vector4 [40.0 10.0 20.0 30.0]
```


## v4+
#### Syntax
`(v4+ & vs)`

#### Arguments
* `vs` zero or more [`Vector4`][v4]s

#### Description
Add [Vector4][v4]s.

Due to our current implementation, `Vector4`s will print out with their components in *alphabetical order* meaning the last component `w` will actually print *first*. This may be surprising if you are expecting the more traditional `x, y, z, w` component order.

#### Examples
```clojure
(v4+)
;; #unity/Vector4 [0.0 0.0 0.0 0.0]
```

```clojure
(v4+ (v4 1 2 3 4))
;; #unity/Vector4 [4.0 1.0 2.0 3.0]
```

```clojure
(v4+ (v4 1 2 3 4) (v4 5 6 7 8))
;; #unity/Vector4 [12.0 6.0 8.0 10.0]
```

```clojure
(v4+ (v4 1 2 3 4) (v4 5 6 7 8) (v4 9 10 11 12))
;; #unity/Vector4 [24.0 15.0 18.0 21.0]
```

## v4div
#### Syntax
`(v4div v x)`

#### Arguments
* `v` [`Vector4`][v4] vector to divide
* `x` `float` scalar to divide by

#### Description
Divide a [Vector4][v4]'s components by a scalar. Note that this is not variadic and the first argument must be a vector.

Due to our current implementation, `Vector4`s will print out with their components in *alphabetical order* meaning the last component `w` will actually print *first*. This may be surprising if you are expecting the more traditional `x, y, z, w` component order.

#### Examples
```clojure
(v4div (v4 2 4 6 8) 2)
;; #unity/Vector4 [4.0 1.0 2.0 3.0]
```

## v4scale
#### Syntax
`(v4scale a b)`

#### Arguments
* `a` [`Vector4`][v4] vector to scale
* `b` [`Vector4`][v4] vector to scale

#### Description
Perform component-wise vector multiplication. Note that this is not variadic.

Due to our current implementation, `Vector4`s will print out with their components in *alphabetical order* meaning the last component `w` will actually print *first*. This may be surprising if you are expecting the more traditional `x, y, z, w` component order.

#### Examples
```clojure
(v4scale (v4 1 2 3 4) (v4 5 6 7 8))
;; #unity/Vector4 [32.0 5.0 12.0 21.0]
```

```clojure
(v4scale (v4 1 2 3 4) (v4 10))
;; #unity/Vector4 [40.0 10.0 20.0 30.0]
```

```clojure
(v4scale (v4 2) (v4 3))
;; #unity/Vector4 [6.0 6.0 6.0 6.0]
```

[v2]: https://docs.unity3d.com/ScriptReference/Vector2.html
[v3]: https://docs.unity3d.com/ScriptReference/Vector3.html
[v4]: https://docs.unity3d.com/ScriptReference/Vector4.html
