### [`v2`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L117) 
#### Syntax
`(v2)`  
`(v2 x)`  
`(v2 x y)`  
#### Description
Constructs a [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html).

  If called with zero arguments, returns [`Vector2/one`](https://docs.unity3d.com/ScriptReference/Vector2-one.html). If called with one argument
  `x` returns, a [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html) with all its coordinates set to `x`.

---

### [`v3`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L137) 
#### Syntax
`(v3)`  
`(v3 x)`  
`(v3 x y z)`  
#### Description
Constructs a [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html).

  If called with zero arguments, returns [`Vector3/one`](https://docs.unity3d.com/ScriptReference/Vector3-one.html). If called with one argument
  `x` returns, a [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html) with all its coordinates set to `x`.

---

### [`v4`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L157) 
#### Syntax
`(v4)`  
`(v4 x)`  
`(v4 x y z w)`  
#### Description
Constructs a [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html).

  If called with zero arguments, returns [`Vector4/one`](https://docs.unity3d.com/ScriptReference/Vector4-one.html). If called with one argument
  `x` returns, a [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html) with all its coordinates set to `x`.

---

### [`qt`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L177) 
#### Syntax
`(qt)`  
`(qt a b c d)`  
#### Description
Constructs a [`Quaternion`](https://docs.unity3d.com/ScriptReference/Quaternion.html).

  If called with zero arguments, returns [`Quaternion/identity`](https://docs.unity3d.com/ScriptReference/Quaternion-identity.html).

---

### [`v2+`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L194) 
#### Syntax
`(v2+ args*)`  
#### Description
Adds [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html)s.

If called with zero arguments, returns [`Vector2/zero`](https://docs.unity3d.com/ScriptReference/Vector2-zero.html). If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v3+`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L206) 
#### Syntax
`(v3+ args*)`  
#### Description
Adds [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)s.

If called with zero arguments, returns [`Vector3/zero`](https://docs.unity3d.com/ScriptReference/Vector3-zero.html). If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v4+`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L218) 
#### Syntax
`(v4+ args*)`  
#### Description
Adds [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html)s.

If called with zero arguments, returns [`Vector4/zero`](https://docs.unity3d.com/ScriptReference/Vector4-zero.html). If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v2-`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L233) 
#### Syntax
`(v2- args*)`  
#### Description
Subtracts [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html)s.

If called with one argument, the negation of that argument is returned; that is, the [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html) that results from multiplying all the components of the input [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html) by -1.

Calls to this function will be inlined if possible.

---

### [`v3-`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L244) 
#### Syntax
`(v3- args*)`  
#### Description
Subtracts [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)s.

If called with one argument, the negation of that argument is returned; that is, the [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html) that results from multiplying all the components of the input [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html) by -1.

Calls to this function will be inlined if possible.

---

### [`v4-`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L255) 
#### Syntax
`(v4- args*)`  
#### Description
Subtracts [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html)s.

If called with one argument, the negation of that argument is returned; that is, the [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html) that results from multiplying all the components of the input [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html) by -1.

Calls to this function will be inlined if possible.

---

### [`v2*`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L268) 
#### Syntax
`(v2* args*)`  
#### Description
Multiplies a [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html) by one or more floats. The [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html) must be the first argument (so the arguments of this function do not commute).

If called with zero arguments, returns [`Vector2/one`](https://docs.unity3d.com/ScriptReference/Vector2-one.html). If called with one argument, returns that argument, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v3*`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L280) 
#### Syntax
`(v3* args*)`  
#### Description
Multiplies a [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html) by one or more floats. The [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html) must be the first argument (so the arguments of this function do not commute).

If called with zero arguments, returns [`Vector3/one`](https://docs.unity3d.com/ScriptReference/Vector3-one.html). If called with one argument, returns that argument, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v4*`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L292) 
#### Syntax
`(v4* args*)`  
#### Description
Multiplies a [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html) by one or more floats. The [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html) must be the first argument (so the arguments of this function do not commute).

If called with zero arguments, returns [`Vector4/one`](https://docs.unity3d.com/ScriptReference/Vector4-one.html). If called with one argument, returns that argument, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v2div`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L307) 
#### Syntax
`(v2div args*)`  
#### Description
Divides a [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html) by one or more floats. The [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html) must be the first argument (so the arguments of this function do not commute).

If called with one [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html), returns that Vector2 with its components inverted.

Calls to this function will be inlined if possible.

---

### [`v3div`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L318) 
#### Syntax
`(v3div args*)`  
#### Description
Divides a [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html) by one or more floats. The [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html) must be the first argument (so the arguments of this function do not commute).

If called with one [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html), returns that Vector3 with its components inverted.

Calls to this function will be inlined if possible.

---

### [`v4div`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L329) 
#### Syntax
`(v4div args*)`  
#### Description
Divides a [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html) by one or more floats. The [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html) must be the first argument (so the arguments of this function do not commute).

If called with one [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html), returns that Vector4 with its components inverted.

Calls to this function will be inlined if possible.

---

### [`qq*`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L351) 
#### Syntax
`(qq* args*)`  
#### Description
Multiplies one or more `Quaternions`.

If called with zero arguments, returns [`Quaternion/identity`](https://docs.unity3d.com/ScriptReference/Quaternion-identity.html). If called with one argument, returns that argument.

Calls to this function will be inlined if possible.

---

### [`qv*`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L365) 
#### Syntax
`(qv* args*)`  
#### Description
Multiplies a [`Quaternion`](https://docs.unity3d.com/ScriptReference/Quaternion.html) by one or more [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)s. The first argument must be a [`Quaternion`](https://docs.unity3d.com/ScriptReference/Quaternion.html), and the remaining arguments must be [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)s.

Calls to this function will be inlined if possible.

---

### [`q*`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L375) 
#### Syntax
`(q* args*)`  
#### Description
Multiplies a [`Quaternion`](https://docs.unity3d.com/ScriptReference/Quaternion.html) by one or more [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)s or [`Quaternion`](https://docs.unity3d.com/ScriptReference/Quaternion.html)s.

Calls to this function will be inlined if possible.

---

### [`euler`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L383) 
#### Syntax
`(euler v)`  
#### Description
Wraps [`Quaternion/Euler`](https://docs.unity3d.com/ScriptReference/Quaternion.Euler.html).

  Calls to this function will be inlined if possible.

---

### [`euler-angles`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L390) 
#### Syntax
`(euler-angles q)`  
#### Description
Wraps the [`Quaternion/eulerAngles`](https://docs.unity3d.com/ScriptReference/Quaternion-eulerAngles.html).

  Calls to this function will be inlined if possible.

---

### [`to-angle-axis`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L397) 
#### Syntax
`(to-angle-axis q)`  
#### Description
Given a [`Quaternion`](https://docs.unity3d.com/ScriptReference/Quaternion.html) `q`, returns a collection containing the angle (float) and axis ([`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)) that represents that [`Quaternion`](https://docs.unity3d.com/ScriptReference/Quaternion.html), as set by the .

  Calls to this function will be inlined if possible.

---

### [`angle-axis`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L404) 
#### Syntax
`(angle-axis angle axis)`  
#### Description
Given an angle (float) and an axis ([`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)), constructs a `Quarternion`, as per [`Quaternion/AngleAxis`](https://docs.unity3d.com/ScriptReference/Quaternion.AngleAxis.html).

  Calls to this function will be inlined if possible.

---

### [`qforward`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L411) 
#### Syntax
`(qforward q)`  
#### Description
Given a [`Quaternion`](https://docs.unity3d.com/ScriptReference/Quaternion.html) `q`, returns the Vector3 derived by multiplying `q` by [`Vector3/forward`](https://docs.unity3d.com/ScriptReference/Vector3-forward.html).

  Calls to this function will be inlined if possible.

---

### [`aa`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L418) 
#### Syntax
`(aa ang x y z)`  
#### Description
Shortcut for angle-axis. `(aa a x y z)` is the same as `(angle-axis a (v3 x y z))`.

  Calls to this function will be inlined if possible.

---

### [`qlookat`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L425) 
#### Syntax
`(qlookat here there)`  
`(qlookat here there up)`  
#### Description
Returns a [`Quaternion`](https://docs.unity3d.com/ScriptReference/Quaternion.html) that faces `there` from `here`, both [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)s. An
   additional `up` [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html) can be provided to specify which direction is 'up'.
   `up` defaults to [`Vector3/up`](https://docs.unity3d.com/ScriptReference/Vector3-up.html).

---

### [`v2scale`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L444) 
#### Syntax
`(v2scale args*)`  
#### Description
Scales one or more [`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html)s, as per [`Vector2/Scale`](https://docs.unity3d.com/ScriptReference/Vector2.Scale.html).

If called with zero arguments, returns [`Vector2/one`](https://docs.unity3d.com/ScriptReference/Vector2-one.html). If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v3scale`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L455) 
#### Syntax
`(v3scale args*)`  
#### Description
Scales one or more [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)s, as per [`Vector3/Scale`](https://docs.unity3d.com/ScriptReference/Vector3.Scale.html).

If called with zero arguments, returns [`Vector3/one`](https://docs.unity3d.com/ScriptReference/Vector3-one.html). If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v4scale`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L466) 
#### Syntax
`(v4scale args*)`  
#### Description
Scales one or more [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html)s, as per [`Vector4/Scale`](https://docs.unity3d.com/ScriptReference/Vector4.Scale.html).

If called with zero arguments, returns [`Vector4/one`](https://docs.unity3d.com/ScriptReference/Vector4-one.html). If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`matrix4x4`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L506) 
#### Syntax
`(matrix4x4)`  
`(matrix4x4 a)`  
`(matrix4x4 r0 r1 r2 r3)`  
`(matrix4x4 a b c d e f g h i j k l m n o p)`  
#### Description
Constructs a [`Matrix4x4`](https://docs.unity3d.com/ScriptReference/Matrix4x4.html)

---

### [`m*`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L531) 
#### Syntax
`(m*)`  
`(m* a)`  
`(m* a b)`  
`(m* a b & args)`  
#### Description
Multiplies one or more [`Matrix4x4`](https://docs.unity3d.com/ScriptReference/Matrix4x4.html)s.

If called with zero arguments, returns [`Matrix4x4/identity`](https://docs.unity3d.com/ScriptReference/Matrix4x4-identity.html). If called with one argument, returns that argument.

Calls to this function will be inlined if possible.

---

### [`determinant`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L550) 
#### Syntax
`(determinant m)`  
#### Description
Wraps [`Matrix4x4/determinant`](https://docs.unity3d.com/ScriptReference/Matrix4x4-determinant.html)

---

### [`transpose`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L555) 
#### Syntax
`(transpose m)`  
#### Description
Wraps [`Matrix4x4/transpose`](https://docs.unity3d.com/ScriptReference/Matrix4x4-transpose.html)

---

### [`column`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L560) 
#### Syntax
`(column m col-inx)`  
#### Description
Wraps [`Matrix4x4/GetColumn`](https://docs.unity3d.com/ScriptReference/Matrix4x4.GetColumn.html)

---

### [`row`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L565) 
#### Syntax
`(row m row-inx)`  
#### Description
Wraps [`Matrix4x4/GetRow`](https://docs.unity3d.com/ScriptReference/Matrix4x4.GetRow.html)

---

### [`put-column`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L570) 
#### Syntax
`(put-column m col-inx col)`  
#### Description
Sets column number `col-inx` of [`Matrix4x4`](https://docs.unity3d.com/ScriptReference/Matrix4x4.html) `m` to the [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html) `col`

---

### [`put-row`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L575) 
#### Syntax
`(put-row m row-inx row)`  
#### Description
Sets row number `row-inx` of [`Matrix4x4`](https://docs.unity3d.com/ScriptReference/Matrix4x4.html) `m` to the [`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html) `row`

---

### [`ortho`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L580) 
#### Syntax
`(ortho left right bottom top znear zfar)`  
#### Description
Wraps [`Matrix4x4/Ortho`](https://docs.unity3d.com/ScriptReference/Matrix4x4.Ortho.html)

---

### [`perspective`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L585) 
#### Syntax
`(perspective fov aspect znear zfar)`  
#### Description
Wraps [`Matrix4x4/Perspective`](https://docs.unity3d.com/ScriptReference/Matrix4x4.Perspective.html)

---

### [`inverse`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L590) 
#### Syntax
`(inverse m)`  
#### Description
Wraps [`Matrix4x4/inverse`](https://docs.unity3d.com/ScriptReference/Matrix4x4-inverse.html)

---

### [`trs`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/linear.clj#L595) 
#### Syntax
`(trs t r s)`  
#### Description
Wraps [`Matrix4x4/TRS`](https://docs.unity3d.com/ScriptReference/Matrix4x4.TRS.html)

---

