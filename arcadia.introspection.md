### [`methods`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/introspection.clj#L32) 
#### Syntax
`(methods t)`  
`(methods t pattern)`  
#### Description
Returns a sequence of `MethodInfo`s sorted by name of all the methods in `t`.
  If a string or regular expression is provided as `pattern` it is used to narrow
  the results to methods with names that contain or match `pattern`.

---

### [`properties`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/introspection.clj#L48) 
#### Syntax
`(properties t)`  
`(properties t pattern)`  
#### Description
Returns a sequence of `PropertyInfo`s sorted by name of all the properties in `t`.
  If a string or regular expression is provided as `pattern` it is used to narrow
  the results to methods with names that contain or match `pattern`.

---

### [`fields`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/introspection.clj#L64) 
#### Syntax
`(fields t)`  
`(fields t pattern)`  
#### Description
Returns a sequence of `FieldInfo`s sorted by name of all the fields in `t`.
  If a string or regular expression is provided as `pattern` it is used to narrow
  the results to methods with names that contain or match `pattern`.

---

### [`constructors`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/introspection.clj#L80) 
#### Syntax
`(constructors t)`  
#### Description
Returns an array of all the constructors in `t`

---

### [`members`](https://github.com/arcadia-unity/Arcadia/blob/master/Source/arcadia/introspection.clj#L85) 
#### Syntax
`(members t)`  
`(members t sr)`  
#### Description
Returns a sequence of all the methods, properties, and fields in `t`

---

