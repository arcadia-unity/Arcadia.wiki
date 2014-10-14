* [add-component](#add-component)
* [create-primitive](#create-primitive)
* [defcomponent](#defcomponent)
* [defwrapper](#defwrapper)
* [destroy](#destroy)
* [editor?](#editor?)
* [get-component](#get-component)
* [instantiate](#instantiate)
* [object-named](#object-named)
* [objects-named](#objects-named)
* [objects-tagged](#objects-tagged)
* [objects-typed](#objects-typed)
* [object-tagged](#object-tagged)
* [object-typed](#object-typed)

add-component
-------------
```clj
(add-component gameobject type)
```
  Add a component to a gameobject
  
  * gameobject - the GameObject recieving the component, a GameObject
  * type       - the type of the component, a Type

create-primitive
----------------
```clj
(create-primitive prim)
```
  Creates a game object with a primitive mesh renderer and appropriate collider.
  
  * prim - the kind of primitive to create, a Keyword or a PrimitiveType.
           Keyword can be one of :sphere :capsule :cylinder :cube :plane :quad

defcomponent
------------
```clj
(defcomponent name fields & method-impls)
```
  Defines a new component.

defwrapper
----------
```clj
(defwrapper class)
(defwrapper class method docstring)
(defwrapper name class method docstring & body)
```
  Wrap static methods of C# classes
  
  * class - the C# class to wrap, a Symbol
  * method - the C# method to wrap, a Symbol
  * docstring - the documentation for the wrapped method, a String
  * name - the name of the corresponding Clojure function, a Symbol
  
  Used internally to wrap parts of the Unity API, but generally useful.

destroy
-------
```clj
(destroy obj)
(destroy obj t)
```
  Removes a gameobject, component or asset.
  
  * obj - the object to destroy, a GameObject, Component, or Asset
  * t   - timeout before destroying object, a float

editor?
-------
```clj
(editor?)
```
  Returns true if called from within the editor. Notably, calls
  from the REPL are considered to be form within the editor

get-component
-------------
```clj
(get-component gameobject type)
```
  Returns the component of Type type if the game object has one attached, nil if it doesn't.
  
  * gameobject - the GameObject to query, a GameObject
  * type - the type of the component to get, a Type or String

instantiate
-----------
```clj
(instantiate original)
(instantiate original position)
(instantiate original position rotation)
```
  Clones the object original and returns the clone.
  
  * original the object to clone, GameObject or Component
  * position the position to place the clone in space, a Vector3
  * rotation the rotation to apply to the clone, a Quaternion

See also [Object.Instantiate](http://docs.unity3d.com/ScriptReference/Object.Instantiate.html) in Unity's reference.

object-named
------------
```clj
(object-named name)
```
  Finds a game object by name and returns it.
  
  * name - The name of the object to find, a String

See also [GameObject.Find](http://docs.unity3d.com/ScriptReference/GameObject.Find.html) in Unity's reference.

objects-named
-------------
```clj
(objects-named name)
```
  Finds game objects by name.
  
  * name - the name of the objects to find, can be A String or regex

objects-tagged
--------------
```clj
(objects-tagged tag)
```
  Returns a list of active GameObjects tagged tag. Returns empty array if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindGameObjectsWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectsWithTag.html) in Unity's reference.

objects-typed
-------------
```clj
(objects-typed type)
```
  Returns a list of all active loaded objects of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectsOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectsOfType.html) in Unity's reference.

object-tagged
-------------
```clj
(object-tagged tag)
```
  Returns one active GameObject tagged tag. Returns null if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html) in Unity's reference.

object-typed
------------
```clj
(object-typed type)
```
  Returns the first active loaded object of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html) in Unity's reference.
```clj
(object-typed UnityEngine.BoxCollider)
```
nil

arcadia.docs=> #'arcadia.docs/print-docs

arcadia.docs=> (print-docs 'arcadia.core)

add-component
-------------
```clj
(add-component gameobject type)
```
  Add a component to a gameobject
  
  * gameobject - the GameObject recieving the component, a GameObject
  * type       - the type of the component, a Type

create-primitive
----------------
```clj
(create-primitive prim)
```
  Creates a game object with a primitive mesh renderer and appropriate collider.
  
  * prim - the kind of primitive to create, a Keyword or a PrimitiveType.
           Keyword can be one of :sphere :capsule :cylinder :cube :plane :quad

defcomponent
------------
```clj
(defcomponent name fields & method-impls)
```
  Defines a new component.

defwrapper
----------
```clj
(defwrapper class)
(defwrapper class method docstring)
(defwrapper name class method docstring & body)
```
  Wrap static methods of C# classes
  
  * class - the C# class to wrap, a Symbol
  * method - the C# method to wrap, a Symbol
  * docstring - the documentation for the wrapped method, a String
  * name - the name of the corresponding Clojure function, a Symbol
  
  Used internally to wrap parts of the Unity API, but generally useful.

destroy
-------
```clj
(destroy obj)
(destroy obj t)
```
  Removes a gameobject, component or asset.
  
  * obj - the object to destroy, a GameObject, Component, or Asset
  * t   - timeout before destroying object, a float

editor?
-------
```clj
(editor?)
```
  Returns true if called from within the editor. Notably, calls
  from the REPL are considered to be form within the editor

get-component
-------------
```clj
(get-component gameobject type)
```
  Returns the component of Type type if the game object has one attached, nil if it doesn't.
  
  * gameobject - the GameObject to query, a GameObject
  * type - the type of the component to get, a Type or String

instantiate
-----------
```clj
(instantiate original)
(instantiate original position)
(instantiate original position rotation)
```
  Clones the object original and returns the clone.
  
  * original the object to clone, GameObject or Component
  * position the position to place the clone in space, a Vector3
  * rotation the rotation to apply to the clone, a Quaternion

See also [Object.Instantiate](http://docs.unity3d.com/ScriptReference/Object.Instantiate.html) in Unity's reference.

object-named
------------
```clj
(object-named name)
```
  Finds a game object by name and returns it.
  
  * name - The name of the object to find, a String

See also [GameObject.Find](http://docs.unity3d.com/ScriptReference/GameObject.Find.html) in Unity's reference.

objects-named
-------------
```clj
(objects-named name)
```
  Finds game objects by name.
  
  * name - the name of the objects to find, can be A String or regex

objects-tagged
--------------
```clj
(objects-tagged tag)
```
  Returns a list of active GameObjects tagged tag. Returns empty array if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindGameObjectsWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectsWithTag.html) in Unity's reference.

objects-typed
-------------
```clj
(objects-typed type)
```
  Returns a list of all active loaded objects of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectsOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectsOfType.html) in Unity's reference.

object-tagged
-------------
```clj
(object-tagged tag)
```
  Returns one active GameObject tagged tag. Returns null if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html) in Unity's reference.

object-typed
------------
```clj
(object-typed type)
```
  Returns the first active loaded object of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html) in Unity's reference.
nil

arcadia.docs=> #'arcadia.docs/examples

arcadia.docs=> #'arcadia.docs/print-docs

arcadia.docs=> (print-docs 'arcadia.core)

add-component
-------------
```clj
(add-component gameobject type)
```
  Add a component to a gameobject
  
  * gameobject - the GameObject recieving the component, a GameObject
  * type       - the type of the component, a Type

create-primitive
----------------
```clj
(create-primitive prim)
```
  Creates a game object with a primitive mesh renderer and appropriate collider.
  
  * prim - the kind of primitive to create, a Keyword or a PrimitiveType.
           Keyword can be one of :sphere :capsule :cylinder :cube :plane :quad

defcomponent
------------
```clj
(defcomponent name fields & method-impls)
```
  Defines a new component.

defwrapper
----------
```clj
(defwrapper class)
(defwrapper class method docstring)
(defwrapper name class method docstring & body)
```
  Wrap static methods of C# classes
  
  * class - the C# class to wrap, a Symbol
  * method - the C# method to wrap, a Symbol
  * docstring - the documentation for the wrapped method, a String
  * name - the name of the corresponding Clojure function, a Symbol
  
  Used internally to wrap parts of the Unity API, but generally useful.

destroy
-------
```clj
(destroy obj)
(destroy obj t)
```
  Removes a gameobject, component or asset.
  
  * obj - the object to destroy, a GameObject, Component, or Asset
  * t   - timeout before destroying object, a float

editor?
-------
```clj
(editor?)
```
  Returns true if called from within the editor. Notably, calls
  from the REPL are considered to be form within the editor

get-component
-------------
```clj
(get-component gameobject type)
```
  Returns the component of Type type if the game object has one attached, nil if it doesn't.
  
  * gameobject - the GameObject to query, a GameObject
  * type - the type of the component to get, a Type or String

instantiate
-----------
```clj
(instantiate original)
(instantiate original position)
(instantiate original position rotation)
```
  Clones the object original and returns the clone.
  
  * original the object to clone, GameObject or Component
  * position the position to place the clone in space, a Vector3
  * rotation the rotation to apply to the clone, a Quaternion

See also [Object.Instantiate](http://docs.unity3d.com/ScriptReference/Object.Instantiate.html) in Unity's reference.

object-named
------------
```clj
(object-named name)
```
  Finds a game object by name and returns it.
  
  * name - The name of the object to find, a String

See also [GameObject.Find](http://docs.unity3d.com/ScriptReference/GameObject.Find.html) in Unity's reference.

objects-named
-------------
```clj
(objects-named name)
```
  Finds game objects by name.
  
  * name - the name of the objects to find, can be A String or regex

objects-tagged
--------------
```clj
(objects-tagged tag)
```
  Returns a list of active GameObjects tagged tag. Returns empty array if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindGameObjectsWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectsWithTag.html) in Unity's reference.

objects-typed
-------------
```clj
(objects-typed type)
```
  Returns a list of all active loaded objects of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectsOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectsOfType.html) in Unity's reference.

object-tagged
-------------
```clj
(object-tagged tag)
```
  Returns one active GameObject tagged tag. Returns null if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html) in Unity's reference.

object-typed
------------
```clj
(object-typed type)
```
  Returns the first active loaded object of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html) in Unity's reference.
nil

arcadia.docs=> #'arcadia.docs/examples

arcadia.docs=> #'arcadia.docs/print-docs

arcadia.docs=> (print-docs 'arcadia.core)

add-component
-------------
```clj
(add-component gameobject type)
```
  Add a component to a gameobject
  
  * gameobject - the GameObject recieving the component, a GameObject
  * type       - the type of the component, a Type

create-primitive
----------------
```clj
(create-primitive prim)
```
  Creates a game object with a primitive mesh renderer and appropriate collider.
  
  * prim - the kind of primitive to create, a Keyword or a PrimitiveType.
           Keyword can be one of :sphere :capsule :cylinder :cube :plane :quad

defcomponent
------------
```clj
(defcomponent name fields & method-impls)
```
  Defines a new component.

defwrapper
----------
```clj
(defwrapper class)
(defwrapper class method docstring)
(defwrapper name class method docstring & body)
```
  Wrap static methods of C# classes
  
  * class - the C# class to wrap, a Symbol
  * method - the C# method to wrap, a Symbol
  * docstring - the documentation for the wrapped method, a String
  * name - the name of the corresponding Clojure function, a Symbol
  
  Used internally to wrap parts of the Unity API, but generally useful.

destroy
-------
```clj
(destroy obj)
(destroy obj t)
```
  Removes a gameobject, component or asset.
  
  * obj - the object to destroy, a GameObject, Component, or Asset
  * t   - timeout before destroying object, a float

editor?
-------
```clj
(editor?)
```
  Returns true if called from within the editor. Notably, calls
  from the REPL are considered to be form within the editor

get-component
-------------
```clj
(get-component gameobject type)
```
  Returns the component of Type type if the game object has one attached, nil if it doesn't.
  
  * gameobject - the GameObject to query, a GameObject
  * type - the type of the component to get, a Type or String

instantiate
-----------
```clj
(instantiate original)
(instantiate original position)
(instantiate original position rotation)
```
  Clones the object original and returns the clone.
  
  * original the object to clone, GameObject or Component
  * position the position to place the clone in space, a Vector3
  * rotation the rotation to apply to the clone, a Quaternion

See also [Object.Instantiate](http://docs.unity3d.com/ScriptReference/Object.Instantiate.html) in Unity's reference.

object-named
------------
```clj
(object-named name)
```
  Finds a game object by name and returns it.
  
  * name - The name of the object to find, a String

See also [GameObject.Find](http://docs.unity3d.com/ScriptReference/GameObject.Find.html) in Unity's reference.

objects-named
-------------
```clj
(objects-named name)
```
  Finds game objects by name.
  
  * name - the name of the objects to find, can be A String or regex

objects-tagged
--------------
```clj
(objects-tagged tag)
```
  Returns a list of active GameObjects tagged tag. Returns empty array if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindGameObjectsWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectsWithTag.html) in Unity's reference.

objects-typed
-------------
```clj
(objects-typed type)
```
  Returns a list of all active loaded objects of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectsOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectsOfType.html) in Unity's reference.

object-tagged
-------------
```clj
(object-tagged tag)
```
  Returns one active GameObject tagged tag. Returns null if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html) in Unity's reference.

object-typed
------------
```clj
(object-typed type)
```
  Returns the first active loaded object of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html) in Unity's reference.
### Examples
```clj
(object-typed UnityEngine.BoxCollider)
```
nil

arcadia.docs=> #'arcadia.docs/print-docs

arcadia.docs=> (print-docs 'arcadia.core)

add-component
-------------
```clj
(add-component gameobject type)
```
  Add a component to a gameobject
  
  * gameobject - the GameObject recieving the component, a GameObject
  * type       - the type of the component, a Type

create-primitive
----------------
```clj
(create-primitive prim)
```
  Creates a game object with a primitive mesh renderer and appropriate collider.
  
  * prim - the kind of primitive to create, a Keyword or a PrimitiveType.
           Keyword can be one of :sphere :capsule :cylinder :cube :plane :quad

defcomponent
------------
```clj
(defcomponent name fields & method-impls)
```
  Defines a new component.

defwrapper
----------
```clj
(defwrapper class)
(defwrapper class method docstring)
(defwrapper name class method docstring & body)
```
  Wrap static methods of C# classes
  
  * class - the C# class to wrap, a Symbol
  * method - the C# method to wrap, a Symbol
  * docstring - the documentation for the wrapped method, a String
  * name - the name of the corresponding Clojure function, a Symbol
  
  Used internally to wrap parts of the Unity API, but generally useful.

destroy
-------
```clj
(destroy obj)
(destroy obj t)
```
  Removes a gameobject, component or asset.
  
  * obj - the object to destroy, a GameObject, Component, or Asset
  * t   - timeout before destroying object, a float

editor?
-------
```clj
(editor?)
```
  Returns true if called from within the editor. Notably, calls
  from the REPL are considered to be form within the editor

get-component
-------------
```clj
(get-component gameobject type)
```
  Returns the component of Type type if the game object has one attached, nil if it doesn't.
  
  * gameobject - the GameObject to query, a GameObject
  * type - the type of the component to get, a Type or String

instantiate
-----------
```clj
(instantiate original)
(instantiate original position)
(instantiate original position rotation)
```
  Clones the object original and returns the clone.
  
  * original the object to clone, GameObject or Component
  * position the position to place the clone in space, a Vector3
  * rotation the rotation to apply to the clone, a Quaternion

See also [Object.Instantiate](http://docs.unity3d.com/ScriptReference/Object.Instantiate.html) in Unity's reference.

object-named
------------
```clj
(object-named name)
```
  Finds a game object by name and returns it.
  
  * name - The name of the object to find, a String

See also [GameObject.Find](http://docs.unity3d.com/ScriptReference/GameObject.Find.html) in Unity's reference.

objects-named
-------------
```clj
(objects-named name)
```
  Finds game objects by name.
  
  * name - the name of the objects to find, can be A String or regex

objects-tagged
--------------
```clj
(objects-tagged tag)
```
  Returns a list of active GameObjects tagged tag. Returns empty array if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindGameObjectsWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectsWithTag.html) in Unity's reference.

objects-typed
-------------
```clj
(objects-typed type)
```
  Returns a list of all active loaded objects of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectsOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectsOfType.html) in Unity's reference.

object-tagged
-------------
```clj
(object-tagged tag)
```
  Returns one active GameObject tagged tag. Returns null if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html) in Unity's reference.

object-typed
------------
```clj
(object-typed type)
```
  Returns the first active loaded object of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html) in Unity's reference.

### Examples

```clj
(object-typed UnityEngine.BoxCollider)
```
nil

arcadia.docs=> #'arcadia.docs/examples

arcadia.docs=> #'arcadia.docs/print-docs

arcadia.docs=> (print-docs 'arcadia.core)

add-component
-------------
```clj
(add-component gameobject type)
```
  Add a component to a gameobject
  
  * gameobject - the GameObject recieving the component, a GameObject
  * type       - the type of the component, a Type

create-primitive
----------------
```clj
(create-primitive prim)
```
  Creates a game object with a primitive mesh renderer and appropriate collider.
  
  * prim - the kind of primitive to create, a Keyword or a PrimitiveType.
           Keyword can be one of :sphere :capsule :cylinder :cube :plane :quad

defcomponent
------------
```clj
(defcomponent name fields & method-impls)
```
  Defines a new component.

defwrapper
----------
```clj
(defwrapper class)
(defwrapper class method docstring)
(defwrapper name class method docstring & body)
```
  Wrap static methods of C# classes
  
  * class - the C# class to wrap, a Symbol
  * method - the C# method to wrap, a Symbol
  * docstring - the documentation for the wrapped method, a String
  * name - the name of the corresponding Clojure function, a Symbol
  
  Used internally to wrap parts of the Unity API, but generally useful.

destroy
-------
```clj
(destroy obj)
(destroy obj t)
```
  Removes a gameobject, component or asset.
  
  * obj - the object to destroy, a GameObject, Component, or Asset
  * t   - timeout before destroying object, a float

editor?
-------
```clj
(editor?)
```
  Returns true if called from within the editor. Notably, calls
  from the REPL are considered to be form within the editor

get-component
-------------
```clj
(get-component gameobject type)
```
  Returns the component of Type type if the game object has one attached, nil if it doesn't.
  
  * gameobject - the GameObject to query, a GameObject
  * type - the type of the component to get, a Type or String

instantiate
-----------
```clj
(instantiate original)
(instantiate original position)
(instantiate original position rotation)
```
  Clones the object original and returns the clone.
  
  * original the object to clone, GameObject or Component
  * position the position to place the clone in space, a Vector3
  * rotation the rotation to apply to the clone, a Quaternion

See also [Object.Instantiate](http://docs.unity3d.com/ScriptReference/Object.Instantiate.html) in Unity's reference.

object-named
------------
```clj
(object-named name)
```
  Finds a game object by name and returns it.
  
  * name - The name of the object to find, a String

See also [GameObject.Find](http://docs.unity3d.com/ScriptReference/GameObject.Find.html) in Unity's reference.

objects-named
-------------
```clj
(objects-named name)
```
  Finds game objects by name.
  
  * name - the name of the objects to find, can be A String or regex

objects-tagged
--------------
```clj
(objects-tagged tag)
```
  Returns a list of active GameObjects tagged tag. Returns empty array if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindGameObjectsWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectsWithTag.html) in Unity's reference.

objects-typed
-------------
```clj
(objects-typed type)
```
  Returns a list of all active loaded objects of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectsOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectsOfType.html) in Unity's reference.

object-tagged
-------------
```clj
(object-tagged tag)
```
  Returns one active GameObject tagged tag. Returns null if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html) in Unity's reference.

object-typed
------------
```clj
(object-typed type)
```
  Returns the first active loaded object of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html) in Unity's reference.

### Examples

```clj
(object-typed UnityEngine.BoxCollider)
```
nil

arcadia.docs=> #'arcadia.docs/examples

arcadia.docs=> #'arcadia.docs/print-docs

arcadia.docs=> (print-docs 'arcadia.core)

add-component
-------------
```clj
(add-component gameobject type)
```
  Add a component to a gameobject
  
  * gameobject - the GameObject recieving the component, a GameObject
  * type       - the type of the component, a Type

create-primitive
----------------
```clj
(create-primitive prim)
```
  Creates a game object with a primitive mesh renderer and appropriate collider.
  
  * prim - the kind of primitive to create, a Keyword or a PrimitiveType.
           Keyword can be one of :sphere :capsule :cylinder :cube :plane :quad

defcomponent
------------
```clj
(defcomponent name fields & method-impls)
```
  Defines a new component.

defwrapper
----------
```clj
(defwrapper class)
(defwrapper class method docstring)
(defwrapper name class method docstring & body)
```
  Wrap static methods of C# classes
  
  * class - the C# class to wrap, a Symbol
  * method - the C# method to wrap, a Symbol
  * docstring - the documentation for the wrapped method, a String
  * name - the name of the corresponding Clojure function, a Symbol
  
  Used internally to wrap parts of the Unity API, but generally useful.

destroy
-------
```clj
(destroy obj)
(destroy obj t)
```
  Removes a gameobject, component or asset.
  
  * obj - the object to destroy, a GameObject, Component, or Asset
  * t   - timeout before destroying object, a float

editor?
-------
```clj
(editor?)
```
  Returns true if called from within the editor. Notably, calls
  from the REPL are considered to be form within the editor

get-component
-------------
```clj
(get-component gameobject type)
```
  Returns the component of Type type if the game object has one attached, nil if it doesn't.
  
  * gameobject - the GameObject to query, a GameObject
  * type - the type of the component to get, a Type or String

instantiate
-----------
```clj
(instantiate original)
(instantiate original position)
(instantiate original position rotation)
```
  Clones the object original and returns the clone.
  
  * original the object to clone, GameObject or Component
  * position the position to place the clone in space, a Vector3
  * rotation the rotation to apply to the clone, a Quaternion

See also [Object.Instantiate](http://docs.unity3d.com/ScriptReference/Object.Instantiate.html) in Unity's reference.

object-named
------------
```clj
(object-named name)
```
  Finds a game object by name and returns it.
  
  * name - The name of the object to find, a String

See also [GameObject.Find](http://docs.unity3d.com/ScriptReference/GameObject.Find.html) in Unity's reference.

objects-named
-------------
```clj
(objects-named name)
```
  Finds game objects by name.
  
  * name - the name of the objects to find, can be A String or regex

objects-tagged
--------------
```clj
(objects-tagged tag)
```
  Returns a list of active GameObjects tagged tag. Returns empty array if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindGameObjectsWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindGameObjectsWithTag.html) in Unity's reference.

objects-typed
-------------
```clj
(objects-typed type)
```
  Returns a list of all active loaded objects of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectsOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectsOfType.html) in Unity's reference.

object-tagged
-------------
```clj
(object-tagged tag)
```
  Returns one active GameObject tagged tag. Returns null if no GameObject was found.
  
  * tag - the tag to seach for, a String

See also [GameObject.FindWithTag](http://docs.unity3d.com/ScriptReference/GameObject.FindWithTag.html) in Unity's reference.

object-typed
------------
```clj
(object-typed type)
```
  Returns the first active loaded object of Type type.
  
  * type - The type to search for, a Type

See also [Object.FindObjectOfType](http://docs.unity3d.com/ScriptReference/Object.FindObjectOfType.html) in Unity's reference.

### Examples

```clj
(object-typed UnityEngine.BoxCollider)
```

```clj
(object-typed nil)
```