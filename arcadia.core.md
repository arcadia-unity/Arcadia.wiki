This is a reflection of the API on the `beta` branch.

### [`log`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L37) 
#### Syntax
`(log & args)`  
#### Description
Log message to the Unity console. Arguments are combined into a string.
#### See Also
* [Unity Console](https://docs.unity3d.com/Manual/Console.html)

---

### [`null->nil`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L47) 
#### Syntax
`(null->nil x)`  
#### Description
Same as `identity`, except if `x` is a null `UnityEngine.Object`,
  will return `nil`.

  More details and rationale are available in [the wiki](https://github.com/arcadia-unity/Arcadia/wiki/Null,-Nil,-and-UnityEngine.Object).

---

### [`null?`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L55) 
#### Syntax
`(null? x)`  
#### Description
Should `x` be considered `nil`? `(null? x)` will evalute to `true` if
  `x` is in fact `nil`, or if `x` is a `UnityEngine.Object` instance
  such that  returns
  `true`. Otherwise will return `false`.

  More details and rationale are available in [the wiki](https://github.com/arcadia-unity/Arcadia/wiki/Null,-Nil,-and-UnityEngine.Object).

---

### [`instantiate`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L70) 
#### Syntax
`(instantiate original)`  
`(instantiate original position)`  
`(instantiate original position rotation)`  
#### Description
Clones the original object and returns the clone. The clone can
  optionally be given a new position or rotation as well.

 Wraps [`Object/Instantiate`](https://docs.unity3d.com/ScriptReference/Object.Instantiate.html).

---

### [`create-primitive`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L89) 
#### Syntax
`(create-primitive prim)`  
`(create-primitive prim name)`  
#### Description
Creates a game object with a primitive mesh renderer and appropriate
  collider. `prim` can be a [`PrimitiveType`](https://docs.unity3d.com/ScriptReference/PrimitiveType.html) or one of `:sphere`
  `:capsule` `:cylinder` `:cube` `:plane` `:quad`. If supplied, the
  third argument should be a string, and will be set as the name of
  the newly created GameObject. Wraps [`GameObject/CreatePrimitive`](https://docs.unity3d.com/ScriptReference/GameObject.CreatePrimitive.html).

---

### [`destroy`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L111) 
#### Syntax
`(destroy obj)`  
`(destroy obj t)`  
#### Description
Removes a GameObject, component or asset. When called with `t`, the removal
  happens after `t` seconds. Wraps [`Object/Destroy`](https://docs.unity3d.com/ScriptReference/Object.Destroy.html).

---

### [`destroy-immediate`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L119) 
#### Syntax
`(destroy-immediate obj)`  
#### Description
Removes a GameObject, component or asset immediately.
   Wraps [`Object/DestroyImmediate`](https://docs.unity3d.com/ScriptReference/Object.DestroyImmediate.html).

---

### [`retire`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L125) 
#### Syntax
`(retire obj)`  
#### Description
If in Play mode, calls [`Object/Destroy`](https://docs.unity3d.com/ScriptReference/Object.Destroy.html), otherwise calls [`Object/DestroyImmediate`](https://docs.unity3d.com/ScriptReference/Object.DestroyImmediate.html).

---

### [`object-typed`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L132) 
#### Syntax
`(object-typed t)`  
#### Description
Returns one live instance of UnityEngine.Object subclass type `t`
  from the scene graph, or `nil` if no such object can be found. Wraps
  [`Object/FindObjectOfType`](https://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html).

---

### [`objects-typed`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L139) 
#### Syntax
`(objects-typed t)`  
#### Description
Returns a sequence of all live instances of UnityEngine.Object subclass
  type `t` in the scene graph. Wraps [`Object/FindObjectsOfType`](https://docs.unity3d.com/ScriptReference/Object.FindObjectsOfType.html).

---

### [`object-named`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L145) 
#### Syntax
`(object-named name-or-regex)`  
#### Description
Returns one live GameObject from the scene graph, the name of which
  matches `name-or-regex`. `name-or-regex` may be a string or a
  regular expression object.

---

### [`objects-named`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L171) 
#### Syntax
`(objects-named name-or-regex)`  
#### Description
Returns a sequence of all live [`GameObject`](https://docs.unity3d.com/ScriptReference/GameObject.html)s in the scene graph, the
  name of which match `name-or-regex`. `name-or-regex` may be a string
  or a regular expression object.

---

### [`object-tagged`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L194) 
#### Syntax
`(object-tagged t)`  
#### Description
Returns one live [`GameObject`](https://docs.unity3d.com/ScriptReference/GameObject.html) tagged `t` from the scene graph,
  or `nil` if no such GameObjects exist.

  Wraps [`GameObject/FindWithTag`](https://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html).

---

### [`objects-tagged`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L202) 
#### Syntax
`(objects-tagged t)`  
#### Description
Returns a sequence of live [`GameObject`](https://docs.unity3d.com/ScriptReference/GameObject.html)s tagged tag. Returns empty
  array if no [`GameObject`](https://docs.unity3d.com/ScriptReference/GameObject.html) was found.
  Wraps [`GameObject/FindGameObjectsWithTag`](https://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectsWithTag.html).

---

### [`gobj`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L228) 
#### Syntax
`(gobj x)`  
#### Description
Coerces `x`, expected to be a GameObject or Component, to a
  corresponding live (non-destroyed) GameObject instance or to `nil` by
  the following policy:

  - If `x` is a live GameObject, returns it.
  - If `x` is a destroyed GameObject, returns `nil`.
  - If `x` is a live Component, returns its containing GameObject.
  - If `x` is a destroyed Component, returns `nil`.
  - If `x` is `nil`, returns `nil`.
  - Otherwise throws an ArgumentException.

---

### [`child+`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L265) 
#### Syntax
`(child+ x child)`  
`(child+ x child world-position-stays)`  
#### Description
Makes GameObject `x` the new parent of GameObject `child`. Returns `child`.

  If `world-position-stays` is true, `child` retains its world position after
  being reparented.

---

### [`child-`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L281) 
#### Syntax
`(child- x child)`  
`(child- x child world-position-stays)`  
#### Description
Removes GameObject `x` as the parent of GameObject `child`, 
  moving `child` to the top of the scene graph hierarchy. Returns `nil`.

  If `world-position-stays` is `true`, `child` retains its world
  position after being reparented.

---

### [`children`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L295) 
#### Syntax
`(children x)`  
#### Description
Gets the live children of GameObject `x` as a persistent vector of
  GameObjects.

---

### [`cmpt`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L315) 
#### Syntax
`(cmpt x t)`  
#### Description
Returns the first live Component of type `t` attached to GameObject
  `x`. Returns `nil` if no such Component is attached.

---

### [`cmpts`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L321) 
#### Syntax
`(cmpts x t)`  
#### Description
Returns all live Components of type `t` attached to GameObject `x`
  as a (possibly empty) array.

---

### [`cmpt+`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L327) 
#### Syntax
`(cmpt+ x t)`  
#### Description
Adds a new Component of type `t` to GameObject `x`. Returns the new Component.

---

### [`cmpt-`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L334) 
#### Syntax
`(cmpt- x t)`  
#### Description
Removes *every* Component of type `t` from GameObject `x`. Returns `nil`.

---

### [`ensure-cmpt`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L346) 
#### Syntax
`(ensure-cmpt x t)`  
#### Description
If GameObject `x` has a component of type `t`, returns it. Otherwise, adds
  a component of type `t` and returns the new instance.

---

### [`with-cmpt`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L365) *macro*
#### Syntax
`(with-cmpt gob bindings & body)`  
#### Description
`binding => name component-type`

  For each binding, binds `name` to an instance of class
  `component-type` attached to GameObject `gob`. If no such instance
  is currently attached to `x`, a new instance of `component-type`
  will be created, attached to `x`, and bound to `name`. `body` is
  then evaluated in the lexical context of all bindings.

---

### [`if-cmpt`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L385) *macro*
#### Syntax
`(if-cmpt gob [cmpt-name cmpt-type] then & else)`  
#### Description
If a component of type `cmpt-type` is attached to GameObject `gob`,
  binds it to `cmpt-name`, then evaluates and returns `then` in the
  lexical scope of that binding. Otherwise evaluates and returns
  `else`, if provided, or returns `nil` if `else` is not provided.

---

### [`descendents`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L400) 
#### Syntax
`(descendents x)`  
#### Description
Returns a sequence containing all descendents of GameObject `x` in
  depth-first order. The descendents of `x` are all GameObjects
  attached as children to `x` in the Unity hierarchy; all of those
  GameObject's children; and so on.

---

### [`available-hooks`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L422) 
#### Syntax
`(available-hooks)`  
#### Description
Returns a sorted seq of all permissible hook event keywords.

---

### [`hook+`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L450) 
#### Syntax
`(hook+ obj event-kw k f)`  
#### Description
Attach a Clojure function, which may be a Var instance, to GameObject
  `obj`. The function `f` will be invoked every time the event
  identified by `event-kw` is triggered by Unity.

  `f` must be a function of 2 arguments, plus however many arguments
  the corresponding Unity event function takes. The first argument is
  the GameObject `obj` that `f` is attached to. The second argument is
  the key `k` it was attached with. The remaining arguments are the
  arguments normally passed to the corresponding Unity event function.

  Returns `nil`.
#### See Also
* [Unity Event Functions](https://docs.unity3d.com/Manual/EventFunctions.html)

---

### [`hook-`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L470) 
#### Syntax
`(hook- obj event-kw key)`  
#### Description
Removes hook function from GameObject `obj` on the Unity event
  corresponding to `event-kw` at `key`, if it exists. Reverse of

```clj
  (hook+ obj event-kw key hook-function)
```

  Returns `nil`.

---

### [`clear-hooks`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L484) 
#### Syntax
`(clear-hooks obj event-kw)`  
#### Description
Removes all hook functions on the Unity event corresponding to
  `event-kw`, regardless of their keys.

---

### [`hook`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L492) 
#### Syntax
`(hook obj event-kw key)`  
#### Description
Retrieves an attached hook function from GameObject
  `obj`. `event-kw` is a keyword specifying the Unity event of the
  hook function, and `key` is the key of the hook function.

  In other words, retrieves any hook function attached via

```clj
  (hook+ obj event-kw key hook-function)
```

  or the equivalent.

---

### [`state`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L521) 
#### Syntax
`(state gobj)`  
`(state gobj k)`  
#### Description
Returns the state of GameObject `go` at key `k`.

---

### [`state+`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L543) 
#### Syntax
`(state+ go k v)`  
#### Description
Sets the state of GameObject `go` to value `v` at key `k`. Returns `v`.

---

### [`state-`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L550) 
#### Syntax
`(state- go k)`  
#### Description
Removes the state of object `go` at key `k`.

---

### [`clear-state`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L557) 
#### Syntax
`(clear-state go)`  
#### Description
Removes all state from the GameObject `go`.

---

### [`update-state`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L564) 
#### Syntax
`(update-state go k f)`  
`(update-state go k f x)`  
`(update-state go k f x y)`  
`(update-state go k f x y z)`  
`(update-state go k f x y z & args)`  
#### Description
Updates the state of GameObject `go` at key `k` with function `f` and
  additional arguments `args`. Args are applied in the same order as
  . Returns the new value of the state at `k`.

---

### [`role`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L692) 
#### Syntax
`(role obj k)`  
#### Description
Returns a map of all hooks and state attached to GameObject `obj` on key `k`. Within the returned map, keys will be either hook event keywords such as `:update`, `:on-collision-enter`, etc, or `:state`.

```clj
(hook+ obj :update :test #'on-update)
(state+ obj :test {:speed 3, :mass 4})

(role obj :test)
;; returns:
;; {:state {:speed 3, :mass 4},
;;  :update #'on-update}
```

---

### [`roles`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L734) 
#### Syntax
`(roles obj)`  
#### Description
Returns a map containing all the roles attached to GameObject
  `obj`. For each entry in this map, the key is the key of some hooks
  or state attached to `obj`, and the value is the map one would get
  by calling `(role obj k)` for that key `k`. For example:

  ```clj
(hook+ obj :update :key-a #'on-update)
(state+ obj :key-a {:speed 3, :mass 4})

(hook+ obj :update :key-b #'other-on-update)
(state+ obj :key-b {:name "bob", :health 5})

(roles obj)
;; returns:
;; {:key-a {:state {:speed 3, :mass 4},
;;          :update #'on-update},
;;  :key-b {:state {:name "bob", :health 5},
;;          :update #'other-on-update}}
  ```
  Roundtrips with `roles+`.

---

### [`defrole`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L811) *macro*
#### Description
`(defrole name entry*)`

Macro for defining roles quickly.
Each entry can be either a key-value pair with a keyword key, such as would normally occur
  in a map intended as an Arcadia role, or an inlined function definition.

Normal key-value pairs get inserted into the generated map. For example,

```clj
(defrole movement
  :state {:speed 3}
  :update #'movement-update)
```

will expand into

```clj
(def movement
  {:state {:speed 3}
   :update #'movement-update})
```

Inlined function definitions have the following syntax:

`(name [args*] body)`

name must be the symbol form of an Arcadia hook keyword. A function
  intended for the `:update` hook, for example, should have the name
  `update`:

```clj
(defrole movement
  :state {:speed 3}
  (update [obj k] ...))
```

Each inlined function definition will *generate a var*, with a name
  constructed as follows: `<name of role>-<name of hook>`

For example, the `movement` role above will generate a var named
  `movement-update` bound to a function with the provided arguments
  and body, and include that var in the generated role map, expanding
  into something like:

```clj
(do
  (defn movement-update [obj k] ...)
  (def movement
    {:state {:speed 3}
     :update #'movement-update}))
```

Note that generating vars is usually a bad idea because it messes with
  tooling and legibility. This macro does it anyway because the hook
  functions should serialize in the Unity scene graph, and that requires
  vars.

---

### [`mutable`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L932) 
#### Syntax
#### Description
Given a persistent representation of a mutable datatype defined via
  `defmutable`, constructs and returns a matching instance of that
  datatype.

Roundtrips with `snapshot`; that is, for any instance `x` of a type defined via `defmutable`,

```clj
(= (snapshot x) (snapshot (mutable (snapshot x))))
```

---

### [`defmutable`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L1088) *macro*
#### Description
`(defmutable [name [fields*] other*])`

  Defines a new serializable, type-hinted, mutable datatype, intended
  for particularly performance or allocation sensitive operations on a
  single thread (such as Unity's main game thread). These datatypes
  support snapshotting to persistent data via `snapshot`, and
  reconstruction from snapshots via `mutable`; snapshotting and
  reconstructing are also integrated into `role+`, `state+`,
  `role`, and `roles`.

  Instances of these types may be converted into persistent
  representations and back via `snapshot` and `mutable`. This
  roundtrips, so if `x` is such an instance:

```clj
(= (snapshot x) (snapshot (mutable (snapshot x))))
```

  If a persistent snapshot is specified as the state argument of
  `set-state`, or as the `:state` value in the map argument of
  `role+`, the `ArcadiaState` component will be populated at the
  appropriate key by the result of calling `mutable` on that
  snapshot. Conversely, `role` and `roles` will automatically convert
  any mutable instances that would otherwise be the values of `:state`
  in the returned map(s) to persistent snapshots.

  `defmutable` serialization, via either `snapshot` or Unity scene-graph
  serialization, does *not* currently preserve reference
  identity. Calling `mutable` on the same snapshot twice will result
  in two distinct instances. It is therefore important to store any
  given `defmutable` instance in just one place in the scene graph.

  Since they define new types, reevaluating `defmutable` forms will
  require also reevaluating all forms that refer to them via type
  hints (otherwise they'll fall back to dynamic
  lookups). `defmutable-once` is like `defmutable`, but will not
  redefine the type if it has already been defined (similar to
  `defonce`).

  As low-level, potentially non-boxing constructs, instances of
  `defmutable` types work particularly well with the `magic` library.

---

### [`defmutable-once`](https://github.com/arcadia-unity/Arcadia/blob/beta/Source/arcadia/core.clj#L1313) *macro*
#### Syntax
`(defmutable-once & [name :as args])`  
#### Description
Like `defmutable`, but will only evaluate if no type with the same name has been defined.

---

