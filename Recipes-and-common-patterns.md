## Recipes

Some basic ideas, procedures, building blocks to empower and get the creative juices flowing. Maybe you're new to Arcadia and you just want to play around and wield the raw power of live-coding reality before digging deep into docs. Even when you're not new to Unity or Clojure, maybe Arcadia programming is a casual art-code activity, it can be challenging to dip back into the unique headspace of conjuring magical digital objects atop this crazy stack of turtles.

### Spawn a cube 3 units in front of the `MainCamera`

```clj
(use 'arcadia.core 'arcadia.linear)

(let [cube (create-primitive :cube "Nice Cube")
      tr-cam (. Camera/main transform)]
  (set! (.. cube transform position)
        (v3+ (. tr-cam position) 
             (v3* (. tr-cam forward) 3))))
```

### Working with side-effecting Unity code

```clj
(let [things (fn-that-gives-things)
      thing-coll (atom [])]
  (.FuncCallThatReturnsVoid (wrapped-fn things)
    (fn [thing] (swap! thing-coll conj thing)))
  @thing-coll)
```



## Patterns

It has been said that a poorly timed garbage collection can really disturb one's well-being in VR. With great power comes great responsibility to prevent VR sickness. That aside, Arcadia is a niche environment whose idioms are yet to be discovered. There are many ways to accomplish one's goals. Some are more legible but produce a ton of garbage.
