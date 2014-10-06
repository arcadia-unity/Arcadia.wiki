## instantiate
`([original position rotation] [original] [original position])`

Clones the object original and returns the clone. Wraps UnityEngine.Object.Instantiate.

### Examples
```clojure
user=> (instantiate (object-named "Main Camera"))
#<GameObject Main Camera(Clone) (UnityEngine.GameObject)>
```

## create-primitive
`([prim])`

Creates a game object with a primitive mesh renderer and appropriate collider.

Supported values for `prim` are `:sphere` `:capsule` `:cylinder` `:cube` `:plane` `:quad`

### Examples
```clojure
user=> (create-primitive :cube)
#<GameObject Cube (UnityEngine.GameObject)>
```

## destroy
`([obj t] [obj])`

Removes a gameobject, component or asset. Wraps UnityEngine.Object.Destroy.

This can only be done at play time. To destroy during edit time, use `destroy-immediate`.

## destroy-immediate
`([obj allowDestroyingAssets] [obj])`

Destroys the object obj immediately. You are strongly recommended to use Destroy instead. Wraps UnityEngine.Object.DestroyImmediate.

### Examples
```clojure
user=> (def the-cube (create-primitive :cube))
#'user/the-cube

user=> the-cube
#<GameObject Cube (UnityEngine.GameObject)>

user=> (destroy-immediate the-cube)
nil

user=> the-cube
#<GameObject null>
```

## object-named
`([name])`

Finds a game object by name and returns it. Wraps GameObject.Find.

### Examples
```clojure
user=> (object-named "Main Camera")
#<GameObject Main Camera (UnityEngine.GameObject)>
```

```clojure
user=> (object-named "The Cube")
nil

user=> (set! (.name (create-primitive :cube)) "The Cube")
"The Cube"

user=> (object-named "The Cube")
#<GameObject The Cube (UnityEngine.GameObject)>
```

## objects-named
`([name])`

Finds game objects by name. Name can be string or regex.

### Examples
```clojure
user=> (objects-named "Main Camera")
(#<GameObject Main Camera (UnityEngine.GameObject)>)
```

```clojure
user=> (dotimes [n 20] (instantiate (object-named "Main Camera")))
nil

user=> (objects-named "Main Camera")
(#<GameObject Main Camera (UnityEngine.GameObject)>)

user=> (objects-named "Main Camera(Clone)")
(#<GameObject Main Camera(Clone) (UnityEngine.GameObject)> #<GameObject Main Camera(Clone) ...)

user=> (count (objects-named "Main Camera(Clone)"))
21

user=> (count (objects-named #".*\(Clone\).*"))
21

user=> (count (objects-named #"Main.*"))
22
```

## object-tagged
`([tag])`

Returns one active GameObject tagged tag. Returns null if no GameObject was found. Wraps GameObject.FindWithTag.

## objects-tagged
`([tag])`

Returns a list of active GameObjects tagged tag. Returns empty array if no GameObject was found. Wraps GameObject.FindGameObjectsWithTag.

## object-typed
`([type])`

Returns the first active loaded object of Type type. Wraps UnityEngine.Object.FindObjectOfType.

## objects-typed
`([type])`

Returns a list of all active loaded objects of Type type. Wraps UnityEngine.Object.FindObjectsOfType.

## get-component
`([gameobject type])`

Returns the component of Type type if the game object has one attached, nil if it doesn't.

### Examples
```clojure
user=> (get-component (object-named "Main Camera") UnityEngine.Camera)
#<Camera Main Camera (UnityEngine.Camera)>
```

```clojure
(import 'UnityEngine.Transform)
(.. (get-component
      (object-named "Main Camera")
      Transform)
    (Translate 20 0 0))
```