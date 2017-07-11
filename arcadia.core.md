## child-
#### Syntax
`(child- obj child)`

#### Arguments
* `obj` `ISceneGraph` The parent object
* `child` `ISceneGraph` The child to remove

#### Description
Move `child` from under `obj` object to the top of the hierarchy. Returns the parent.

#### Examples
```clojure
(defn unparent-all-children [obj]
  (doseq [child (children obj)]
    (child- obj child)))
```

## child+
#### Syntax
`(child+ obj child)`  
`(child+ obj child transform-to)`

#### Arguments
* `obj` `ISceneGraph` The new parent
* `child` `ISceneGraph` Object to move
* `transform-to` `bool` If `true`, recalculate local transform relative new parent. `false` by default

#### Description
Moves `child` under `obj` in the hierarchy, optionally recalculating its local transform if `transform-to` is `true`. Returns the parent.

#### Examples
```clojure
;; attach a cube to the main camera
(child+ (object-named "Main Camera")
        (create-primitive :cube))
```

## children
#### Syntax
`(children obj)`

#### Arguments
* `obj` `ISceneGraph` The object in question

#### Description
Returns a vector of all immediate `GameObject`s under `obj` in the hierarchy.

#### Examples
```clojure
(defn destroy-all-children [obj]
  (doseq [child (children obj)]
    (destroy child)))
```

## cmpt
#### Syntax
`(cmpt obj t)`

#### Arguments
* `obj` `IEntityComponent` The object in question
* `t` `System.Type` The type of the component to get

#### Description
Returns the first component typed `t` attached to `obj`

#### Examples
```clojure
(cmpt (object-named Main Camera) UnityEngine.Camera)
;; #unity/Camera -1070
```

## cmpt-
#### Syntax
`(cmpt- obj t)`

#### Arguments
* `obj` `IEntityComponent` The object in question
* `t` `System.Type` The type of the component to remove

#### Description
Removes all components of type `t` from `obj` and returns `nil`

#### Examples
```clojure
(cmpt- (object-named Main Camera) UnityEngine.Camera)
;; nil
```

## cmpt+
#### Syntax
`(cmpt+ obj t)`

#### Arguments
* `obj` `IEntityComponent` The object in question
* `t` `System.Type` The type of the component to add

#### Description
Adds a component of type `t` to `obj` and returns the component new instance

#### Examples
```clojure
(cmpt+ (object-named "Main Camera") UnityEngine.Rigidbody)
;; #unity/Rigidbody -1556
```

## cmpts
#### Syntax
`(cmpts obj t)`

#### Arguments
* `obj` `IEntityComponent` The object in question
* `t` `System.Type` The type of the components to get

#### Description
Returns a vector of all components typed `t` attached to `obj`

<!-- #### Examples -->


## create-primitive
#### Syntax
`(create-primitive prim)`

#### Arguments
* `prim` a `PrimitiveType` or one of `:sphere` `:capsule` `:cylinder` `:cube` `:plane` `:quad`. 

#### Description
Creates a game object with a primitive mesh renderer and appropriate collider. Wraps GameObject/CreatePrimitive.

#### Examples
```clojure
;; create the default Unity cube
(create-primitive :cube)
```

## destroy

#### Syntax
`(destroy obj)`  
`(destroy obj t)`  

#### Arguments
* `obj` `UnityEngine.Object` Object to destroy
* `t` `Double` Seconds in the future to destroy the object

#### Description
Removes a gameobject, component or asset. When called with t, the removal happens after t seconds. Wraps UnityEngine.Object/Destroy.

The difference between destroy and destroy-immediate is still being worked out.

#### Examples
```clojure
;; remove the default camera
(destroy (object-named "Main Camera"))
```

```clojure
;; remove every object with player in its name
(doseq [o (objects-named #".*player.*")]
  (destroy o))
```

```clojure
;; remember that map is lazy, so the following will
;; not work as expected
(map destroy (objects-named #".*player.*"))
;; instead, force evaluation with dorun or do all
(dorun (map destroy (objects-named #".*player.*")))
;; mapv returns a vector, and also forces evaluation
(mapv destroy (objects-named #".*player.*"))
```

## destroy-immediate
## ensure-cmpt
## gobj
## gobj-seq
## hook
## hook-
## hook?
## hook+
## hook-clear
## hook-fns
## hooks
## hook-types
## hook-var
## IEntityComponent
## if-cmpt

## instantiate

#### Syntax
`(instantiate original)`  
`(instantiate original position)`  
`(instantiate original position rotation)`

#### Arguments
* `original` `UnityEngine.Object` Object to clone
* `position` `Vector3` Position in world coordinates to place new clone
* `rotation` `Quaternion` Rotation to apply to new clone

#### Description
Clones the original object and returns the clone. The clone can optionally be given a new position or rotation as well. Wraps UnityEngine.Object/Instantiate.

#### Examples
```clojure
;; create a new camera identical to the default camera   
(let [new-camera (instantiate (object-named "Main Camera"))]
  new-camera          ;; => #unity/Object -6904
  (.name new-camera)) ;; "Main Camera(Clone)"
```

```clojure
;; create a new camera at a new position
(instantiate (object-named "Main Camera")
             (v3 100 20 10))
```

```clojure
;; create a new camera at a new position
;; looking at the origin
(instantiate (object-named "Main Camera")
             (v3 100 20 10)
             (qlookat (v3 100 20 10)
                      (v3 0)))
```

## ISceneGraph

## log

#### Syntax
`(log & args)`

#### Arguments
* `args` Values to log

#### Description
Log message to the Unity console. Arguments are combined into a string.

#### Examples
```clojureclojure
;; strings work
(log "Hello, Arcadia!")
```

```clojure
;; arguments are combined as in str
(let [n (rand)]
  (log "Want a number? " n ". Done!"))
```

## null-obj?

#### Syntax
`(null-obj? x)`

#### Arguments
* `x` Object to test

#### Description
Is x nil?

This test is complicated by the fact that Unity uses a custom null object that evaluates to true in normal circumstances. null-obj? will return true if x is nil or Unity's null object.

#### Examples

```clojure
;; Unity interop calls will return Unity's null object
;; The Main Camera has no Rigidbody by default
(let [rb (.GetComponent
           (object-named "Main Camera")
           UnityEngine.Rigidbody)]
  rb              ;; => #unity/Object 0
  (boolean rb)    ;; => true
  (null-obj? rb)) ;; => true
```

```clojure
;; arcadia functions use null-obj? internally to present
;; a more consistent view of the Unity scene graph
(cmpt (object-named "Main Camera") UnityEngine.Rigidbody) ;; => nil
```

## object-named
#### Syntax
`(object-named name)`

#### Arguments
* `name` `String` The name to search for

#### Description
Returns the first `GameObject` named `name` or `nil` if nothing is found. Wraps `UnityEngine.GameObject/Find`.

#### Examples
```clojure
(object-named "Main Camera")
;; #unity/GameObject -1066
```

```clojure
(object-named "Does Not Exist")
;; nil
```

## objects-named
#### Syntax
`(objects-named name)`

#### Arguments
* `name` `String` or `Regex` The name or pattern to search for

#### Description
Returns a sequence of all GameObjects named `name`.

#### Examples
```clojure
(objects-named "Main Camera")
;; (#unity/GameObject -1066)
```

```clojure
(objects-named "Does Not Exist")
;; ()
```

```clojure
(do (dotimes [_ 4] 
      (create-primitive :cube))
    (objects-named #"Cube.*"))
;; (#unity/GameObject -2002 #unity/GameObject -1992 #unity/GameObject -1982 #unity/GameObject -1972)
```

## objects-tagged
#### Syntax
`(objects-tagged tag)`

#### Arguments
* `tag` `String` The tag to search for. Must be registered in the [Unity Tag Manager][tagman].

#### Description
Returns an array of active GameObjects tagged `tag`. Returns empty array if no `GameObject` was found. If `tag` is not registered with the [Unity Tag Manager][tagman] an exception will be thrown.

#### Examples
```clojure
(objects-tagged "MainCamera")
;; (#unity/GameObject -1066)
```

```clojure
(objects-tagged "Finish")
;; ()
```

```clojure
(type (objects-tagged "Finish"))
;; UnityEngine.GameObject[]
```

## objects-typed
#### Syntax
`(objects-typed type)`

#### Arguments
* `type` `System.Type` The type to search for

#### Description
Returns an array of all active objects of Type `type`. The order is consistent but undefined. Wraps `UnityEngine.Object/FindObjectsOfType`.

#### Examples
```clojure
(objects-typed UnityEngine.Camera)
;; (#unity/Camera -1070)
```

```clojure
(objects-typed UnityEngine.Light)
;; (#unity/Light -1082)
```

```clojure
(objects-typed UnityEngine.GameObject)
;; (#unity/GameObject -1078 #unity/GameObject -1066)
```

```clojure
(objects-typed UnityEngine.Component)
;; (#unity/Light -1082 #unity/Transform -1080 #unity/AudioListener -1076 #unity/FlareLayer -1074 #unity/GUILayer -1072 #unity/Camera -1070 #unity/Transform -1068)
```

```clojure
(objects-typed UnityEngine.BoxCollider)
;; ()
```

## object-tagged
#### Syntax
`(object-tagged tag)`

#### Arguments
* `tag` `String` The tag to search for. Must be registered in the [Unity Tag Manager][tagman].

#### Description
Returns the first active `GameObject` tagged `tag` or `nil` if nothing is found. If `tag` is not registered with the [Unity Tag Manager][tagman] an exception will be thrown. Wraps `UnityEngine.GameObject/FindWithTag`.

#### Examples
```clojure
(object-tagged "MainCamera")
;; #unity/GameObject -1066
```

```clojure
(object-tagged "Finish")
;; nil
```


## object-typed
#### Syntax
`(object-typed type)`

#### Arguments
* `type` `System.Type` The type to search for

#### Description
Returns the first active object of Type `type`. The object selected seems to be the first object in the array returned by `objects-typed`. Wraps `UnityEngine.Object/FindObjectOfType`.

#### Examples
```clojure
(object-typed UnityEngine.Camera)
;; #unity/Camera -1070
```

```clojure
(object-typed UnityEngine.Light)
;; #unity/Light -1082
```

```clojure
(object-typed UnityEngine.GameObject)
;; #unity/GameObject -1078
```

```clojure
(object-typed UnityEngine.Component)
;; #unity/Light -1082
```

```clojure
(object-typed UnityEngine.BoxCollider)
;; nil
```

## obj-nil

#### Syntax
`(obj-nil x)`

#### Description
Inlined version of null-obj? Could be merged in the future.

#### Arguments
* `x` Object to test

## parent
#### Syntax
`(parent obj)`

#### Description
The object that contains `obj`, or `nil` if it is at the top of the hierarchy

#### Arguments
* `obj` `ISceneGraph` Object in question

## remove-state!
## retire
## role
## role-
## role+
## roles
## set-state!
## state
## update-state!
## with-cmpt
## with-gobj


[tagman]: https://docs.unity3d.com/Manual/class-TagManager.html