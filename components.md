Unity's primary scripting interface is based around 'Components'. Unity's documentation is quite thorough.

* [Using Components](http://docs.unity3d.com/Manual/UsingComponents.html)
* [The GameObject-Component Relationship](http://docs.unity3d.com/Manual/TheGameObject-ComponentRelationship.html)
* [Controlling GameObjects Components](http://docs.unity3d.com/Manual/ControllingGameObjectsComponents.html)
* [The Component-Script Relationship](http://docs.unity3d.com/Manual/TheComponent-ScriptRelationship.html)
* [Component Reference](http://docs.unity3d.com/ScriptReference/Component.html)

## Pure Clojure Components

Arcadia allows you to write components in pure Clojure, using the `defcomponent` form in the `arcadia.core` namespace.

```clj
;; http://docs.unity3d.com/ScriptReference/MonoBehaviour.OnCollisionStay2D.html
(defcomponent ExampleClass [^float rechargeRate
                            ^float batteryLevel]
  (OnCollisionStay2D [this coll]
    (if (= "RechargePoint" (.. coll gameObject tag))
      (set! batteryLevel (float (min 100 (+ batteryLevel (* rechargeRate Time/deltaTime))))))))
```

This will emit a Unity component that can be attached to GameObjects, and will even show up in the inspector. 