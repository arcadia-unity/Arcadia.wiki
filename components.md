Unity's primary scripting interface is based around 'Components'. Unity's documentation is quite thorough.

* [Using Components](http://docs.unity3d.com/Manual/UsingComponents.html)
* [The GameObject-Component Relationship](http://docs.unity3d.com/Manual/TheGameObject-ComponentRelationship.html)
* [Controlling GameObjects Components](http://docs.unity3d.com/Manual/ControllingGameObjectsComponents.html)
* [The Component-Script Relationship](http://docs.unity3d.com/Manual/TheComponent-ScriptRelationship.html)
* [Component Reference](http://docs.unity3d.com/ScriptReference/Component.html)

### Writing Components

You can create a new component by creating a new `.clj` file in your Scripts folder using your IDE, or one of Arcadia's menus

![](http://cl.ly/Y15i/.png)
![](http://cl.ly/Y1FR/.png)

Arcadia allows you to write components in pure Clojure, using the `defcomponent` form in the `arcadia.core` namespace. For example,

```clj
;; http://docs.unity3d.com/ScriptReference/MonoBehaviour.OnCollisionStay2D.html
(defcomponent ExampleClass [^float rechargeRate
                            ^float batteryLevel]
  (OnCollisionStay2D [this coll]
    (if (= "RechargePoint" (.. coll gameObject tag))
      (set! batteryLevel (float (min 100 (+ batteryLevel (* rechargeRate Time/deltaTime))))))))
```

This will emit a Unity component that can be attached to GameObjects, and will even show up in the inspector.

### Compilation

When Unity regains focus, it will check to see if any files have changed. Any .clj files with changes will be recompiled and AOT'd to the Compiled folder. This is significant, because you *will not see* any changes made to your component until you switch back to Unity to trigger a recompile.

### Attaching Components

There are a few ways to attach your component to a GameObject.

* The Component Menu `Component > Scripts > namespace > ComponentName`

![](http://cl.ly/Y1JJ/.png)

* The Add Component button in the Inspector, which is searchable

![](http://cl.ly/Y1ii/.gif)

* **NOT SUPPORTED** With C# components, you can drag the file from the Project tab onto a GameObject and it will attache the Component associated with that script. Arcadia *does not* support this behavior yet.