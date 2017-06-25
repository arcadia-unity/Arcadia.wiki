## child-
## child+
## children
## cmpt
## cmpt-
## cmpt+
## cmpts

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
## objects-named
## objects-tagged
## objects-typed
## object-tagged
## object-typed

## obj-nil

#### Syntax
`(obj-nil x)`

#### Description
Inlined version of null-obj? Could be merged in the future.

#### Arguments
* `x` Object to test

## parent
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
