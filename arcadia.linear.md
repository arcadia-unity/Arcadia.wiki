### [`v2`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L117) 
#### Syntax
`(v2)`  
`(v2 x)`  
`(v2 x y)`  
#### Description
Constructs a UnityEngine.Vector2

---

### [`v3`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L134) 
#### Syntax
`(v3)`  
`(v3 x)`  
`(v3 x y z)`  
#### Description
Constructs a UnityEngine.Vector3

---

### [`v4`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L151) 
#### Syntax
`(v4)`  
`(v4 x)`  
`(v4 x y z w)`  
#### Description
Constructs a UnityEngine.Vector4

---

### [`qt`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L168) 
#### Syntax
`(qt)`  
`(qt a b c d)`  
#### Description
Constructs a UnityEngine.Quaternion

---

### [`v2+`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L183) 
#### Syntax
`(v2+ args*)`  
#### Description
Adds UnityEngine.Vector2s.

If called with zero arguments, returns the zero vector. If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v3+`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L195) 
#### Syntax
`(v3+ args*)`  
#### Description
Adds UnityEngine.Vector3s.

If called with zero arguments, returns the zero vector. If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v4+`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L207) 
#### Syntax
`(v4+ args*)`  
#### Description
Adds UnityEngine.Vector4s.

If called with zero arguments, returns the zero vector. If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v2-`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L222) 
#### Syntax
`(v2- args*)`  
#### Description
Subtracts UnityEngine.Vector2s.

If called with one argument, the negation of that argument is returned; that is, the Vector2 that results from multiplying all the components of the input Vector2 by -1.

Calls to this function will be inlined if possible.

---

### [`v3-`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L233) 
#### Syntax
`(v3- args*)`  
#### Description
Subtracts UnityEngine.Vector3s.

If called with one argument, the negation of that argument is returned; that is, the Vector3 that results from multiplying all the components of the input Vector3 by -1.

Calls to this function will be inlined if possible.

---

### [`v4-`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L244) 
#### Syntax
`(v4- args*)`  
#### Description
Subtracts UnityEngine.Vector4s.

If called with one argument, the negation of that argument is returned; that is, the Vector4 that results from multiplying all the components of the input Vector4 by -1.

Calls to this function will be inlined if possible.

---

### [`v2*`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L257) 
#### Syntax
`(v2* args*)`  
#### Description
Multiplies a UnityEngine.Vector2 by one or more floats. The UnityEngine.Vector2 must be the first argument (so the arguments of this function do not commute).

If called with zero arguments, returns UnityEngine.Vector2/one. If called with one argument, returns that argument, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v3*`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L269) 
#### Syntax
`(v3* args*)`  
#### Description
Multiplies a UnityEngine.Vector3 by one or more floats. The UnityEngine.Vector3 must be the first argument (so the arguments of this function do not commute).

If called with zero arguments, returns UnityEngine.Vector3/one. If called with one argument, returns that argument, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v4*`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L281) 
#### Syntax
`(v4* args*)`  
#### Description
Multiplies a UnityEngine.Vector4 by one or more floats. The UnityEngine.Vector4 must be the first argument (so the arguments of this function do not commute).

If called with zero arguments, returns UnityEngine.Vector4/one. If called with one argument, returns that argument, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v2div`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L296) 
#### Syntax
`(v2div args*)`  
#### Description
Divides a UnityEngine.Vector2 by one or more floats. The UnityEngine.Vector2 must be the first argument (so the arguments of this function do not commute).

If called with one UnityEngine.Vector2, returns that Vector2 with its components inverted.

Calls to this function will be inlined if possible.

---

### [`v3div`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L307) 
#### Syntax
`(v3div args*)`  
#### Description
Divides a UnityEngine.Vector3 by one or more floats. The UnityEngine.Vector3 must be the first argument (so the arguments of this function do not commute).

If called with one UnityEngine.Vector3, returns that Vector3 with its components inverted.

Calls to this function will be inlined if possible.

---

### [`v4div`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L318) 
#### Syntax
`(v4div args*)`  
#### Description
Divides a UnityEngine.Vector4 by one or more floats. The UnityEngine.Vector4 must be the first argument (so the arguments of this function do not commute).

If called with one UnityEngine.Vector4, returns that Vector4 with its components inverted.

Calls to this function will be inlined if possible.

---

### [`qq*`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L340) 
#### Syntax
`(qq* args*)`  
#### Description
Multiplies one or more UnityEngine.Quaternions.

If called with zero arguments, returns UnityEngine.Quaternion/identity. If called with one argument, returns that argument.

Calls to this function will be inlined if possible.

---

### [`qv*`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L354) 
#### Syntax
`(qv* args*)`  
#### Description
Multiplies a UnityEngine.Quaternion by one or more UnityEngine.Vector3s. The first argument must be a Quaternion, and the remaining arguments must be Vector3s.

Calls to this function will be inlined if possible.

---

### [`q*`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L364) 
#### Syntax
`(q* args*)`  
#### Description
Multiplies a UnityEngine.Quaternion by one or more UnityEngine.Vector3s or Quaternions.

Calls to this function will be inlined if possible.

---

### [`euler`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L372) 
#### Syntax
`(euler v)`  
#### Description
Wraps UnityEngine.Quaternion/Euler.

  Calls to this function will be inlined if possible.

---

### [`euler-angles`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L379) 
#### Syntax
`(euler-angles q)`  
#### Description
Wraps the eulerAngles method of UnityEngine.Quaternion.

  Calls to this function will be inlined if possible.

---

### [`to-angle-axis`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L386) 
#### Syntax
`(to-angle-axis q)`  
#### Description
Given a Quaternion q, returns a collection containing the angle (float) and axis (Vector3) that represents that Quaternion, as set by the ToAngleAxis method of Quaternions.

  Calls to this function will be inlined if possible.

---

### [`angle-axis`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L393) 
#### Syntax
`(angle-axis angle axis)`  
#### Description
Given an angle (float) and an axis (Vector3), constructs a Quarternion, as per UnityEngine.Quaternion/AngleAxis.

  Calls to this function will be inlined if possible.

---

### [`qforward`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L400) 
#### Syntax
`(qforward q)`  
#### Description
Given a Quaternion q, returns the Vector3 derived by multiplying q by UnityEngine.Vector3/forward.

  Calls to this function will be inlined if possible.

---

### [`aa`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L407) 
#### Syntax
`(aa ang x y z)`  
#### Description
Shortcut for angle-axis. (aa a x y z) is the same as (angle-axis a (v3 x y z)).

  Calls to this function will be inlined if possible.

---

### [`v2scale`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L430) 
#### Syntax
`(v2scale args*)`  
#### Description
Scales one or more UnityEngine.Vector2s, as per UnityEngine.Vector2/Scale.

If called with zero arguments, returns UnityEngine.Vector2/one. If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v3scale`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L441) 
#### Syntax
`(v3scale args*)`  
#### Description
Scales one or more UnityEngine.Vector3s, as per UnityEngine.Vector3/Scale.

If called with zero arguments, returns UnityEngine.Vector3/one. If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`v4scale`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L452) 
#### Syntax
`(v4scale args*)`  
#### Description
Scales one or more UnityEngine.Vector4s, as per UnityEngine.Vector4/Scale.

If called with zero arguments, returns UnityEngine.Vector4/one. If called with one argument, that argument is returned, as with `identity`.

Calls to this function will be inlined if possible.

---

### [`matrix4x4`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L492) 
#### Syntax
`(matrix4x4)`  
`(matrix4x4 a)`  
`(matrix4x4 r0 r1 r2 r3)`  
`(matrix4x4 a b c d e f g h i j k l m n o p)`  
#### Description
Constructs a 4x4 Matrix

---

### [`m*`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L517) 
#### Syntax
`(m*)`  
`(m* a)`  
`(m* a b)`  
`(m* a b & args)`  
#### Description
Multiplies matrices

---

### [`determinant`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L532) 
#### Syntax
`(determinant m)`  
#### Description
Wraps UnityEditor.Matrix4x4.Determinant

---

### [`transpose`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L537) 
#### Syntax
`(transpose m)`  
#### Description
Wraps UnityEditor.Matrix4x4.transpose

---

### [`column`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L542) 
#### Syntax
`(column m col-inx)`  
#### Description
Wraps UnityEditor.Matrix4x4.GetColumn

---

### [`row`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L547) 
#### Syntax
`(row m row-inx)`  
#### Description
Wraps UnityEditor.Matrix4x4.GetRow

---

### [`ortho`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L558) 
#### Syntax
`(ortho left right bottom top znear zfar)`  
#### Description
Wraps UnityEditor.Matrix4x4.Ortho

---

### [`perspective`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L563) 
#### Syntax
`(perspective fov aspect znear zfar)`  
#### Description
Wraps UnityEditor.Matrix4x4.Perspective

---

### [`inverse`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L568) 
#### Syntax
`(inverse m)`  
#### Description
Wraps UnityEditor.Matrix4x4.Inverse

---

### [`trs`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/linear.clj#L573) 
#### Syntax
`(trs t r s)`  
#### Description
Wraps UnityEditor.Matrix4x4.TRS

---

