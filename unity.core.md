## instantiate
`([original position rotation] [original] [original position])`

Clones the object original and returns the clone. Wraps UnityEngine.Object.Instantiate.

### Examples
```clojure
user=> (use 'unity.core)
nil
user=> (instantiate (object-named "Main Camera"))
#<GameObject Main Camera(Clone) (UnityEngine.GameObject)>
```

## create-primitive
`([prim])`

Creates a game object with a primitive mesh renderer and appropriate collider.

Supported values for `prim` are `:sphere` `:capsule` `:cylinder` `:cube` `:plane` `:quad`

### Examples
```clojure
user=> (use 'unity.core)
user=> (create-primitive :cube)
#<GameObject Cube (UnityEngine.GameObject)>
```

## destroy
`([obj t] [obj])`

Removes a gameobject, component or asset. Wraps UnityEngine.Object.Destroy.

## destroy-immediate
`([obj allowDestroyingAssets] [obj])`

Destroys the object obj immediately. You are strongly recommended to use Destroy instead. Wraps UnityEngine.Object.DestroyImmediate.

## object-named
`([name])`

Finds a game object by name and returns it. Wraps GameObject.Find.

## objects-named
`([name])`

Finds game objects by name. Name can be string or regex.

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