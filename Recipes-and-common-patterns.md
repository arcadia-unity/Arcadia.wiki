# Recipes and common patterns

## Spawn a cube 3 units in front of the `MainCamera`

```
(use 'arcadia.core 'arcadia.linear)

(let [cube (create-primitive :cube "Nice Cube")
      tr-cam (. Camera/main transform)]
  (set! (.. cube transform position)
        (v3+ (. tr-cam position) 
             (v3* (. tr-cam forward) 3))))
```