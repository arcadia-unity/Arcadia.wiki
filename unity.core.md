### defcomponent

```
Defines a new component.
  
  name          - name of the component, a Symbol
  fields        - the fields of the component, a vector. all are public and
                  mutable by default to interact with Unity more seamlessly.
                  typehint them with primitive types to get them to show up
                  in the inspector.
  methods-impls - method implementation forms in the style of deftype, forms.
                  the exception is that Unity native messages do not need
                  protocol declarations. These are added for you.
```

#### Examples

```clj
;; http://docs.unity3d.com/ScriptReference/MonoBehaviour.OnMouseEnter.html
(import 'UnityEngine.Color)
(defcomponent ExampleClass []
  (OnMouseEnter [this]
    (set! (.. this renderer material color)
          Color/red)))
```

```clj
;; http://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html
(defcomponent ExampleClass []
  (Update [this]
    (.. this transform (Translate 0 0 (* Time/deltaTime 1)))))
```

```clj
;; http://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html
(defcomponent ExampleClass []
  (Update [this]
    (.. this transform (Translate 0 0 (* Time/deltaTime 1)))))
```

```clj
;; http://docs.unity3d.com/ScriptReference/MonoBehaviour.OnCollisionEnter2D.html
(defcomponent ExampleClass []
  (OnCollisionEnter2D [this coll]
    (if (= "Enemy" (.. coll gameObject tag))
      (.. coll gameObject (SendMessage "ApplyDamage" 10)))))
```

```clj
;; http://docs.unity3d.com/ScriptReference/MonoBehaviour.OnCollisionStay2D.html
(defcomponent ExampleClass [^float rechargeRate
                            ^float batteryLevel]
  (OnCollisionStay2D [this coll]
    (if (= "RechargePoint" (.. coll gameObject tag))
      (set! batteryLevel (float (min 100 (+ batteryLevel (* rechargeRate Time/deltaTime))))))))
```

### instantiate
```
([original position rotation] [original] [original position])
  Clones the object original and returns the clone.
  
  original - the object to clone, GameObject or Component
  position - the position to place the clone in space, a Vector3
  rotation - the rotation to apply to the clone, a Quaternion
```

#### Examples
```clojure
user=> (instantiate (object-named "Main Camera"))
#<GameObject Main Camera(Clone) (UnityEngine.GameObject)>
```

### create-primitive
```
([prim])
  Creates a game object with a primitive mesh renderer and appropriate collider.
  
  prim - the kind of primitive to create, a Keyword or a PrimitiveType.
         Keyword can be one of :sphere :capsule :cylinder :cube :plane :quad
```

#### Examples
```clojure
user=> (create-primitive :cube)
#<GameObject Cube (UnityEngine.GameObject)>
```

### destroy
```
([obj t] [obj])
  Removes a gameobject, component or asset.
  
  obj - the object to destroy, a GameObject, Component, or Asset
  t   - timeout before destroying object, a float
```

### destroy-immediate
```
([obj allowDestroyingAssets] [obj])
  Destroys the object obj immediately. You are strongly recommended to use Destroy instead.
  
  obj - the object to destroy, a GameObject, Component, or Asset
  allowDestroyingAssets - true to allow Assets to be deleted from disk, a bool   
```

#### Examples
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

### object-named
```
([name])
  Finds a game object by name and returns it.
  
  name - The name of the object to find, a String
```

#### Examples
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

### objects-named
```
([name])
  Finds game objects by name.
  
  name - the name of the objects to find, can be A String or regex
```

#### Examples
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

### object-tagged
```
([tag])
  Returns one active GameObject tagged tag. Returns null if no GameObject was found.
  
  tag - the tag to seach for, a String
```

### objects-tagged
```
([tag])
  Returns a list of active GameObjects tagged tag. Returns empty array if no GameObject was found.
  
  tag - the tag to seach for, a String
```

### object-typed
```
([type])
  Returns the first active loaded object of Type type.
  
  type - The type to search for, a Type
```

### objects-typed
```
([type])
  Returns a list of all active loaded objects of Type type.
  
  type - The type to search for, a Type
```

### get-component
```
([gameobject type])
  Returns the component of Type type if the game object has one attached, nil if it doesn't.
```

#### Examples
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