The most important functions are [hydrate](#hydrate), [dehydrate](#dehydrate), and [populate!](#populate!)

* [assoc-in-mv](#assoc-in-mv)
* [deep-merge-mv](#deep-merge-mv)
* [dehydrate](#dehydrate)
* [hydrate](#hydrate)
* [populate!](#populate!)
* [register-type](#register-type)
* [select-paths-mv](#select-paths-mv)
* [unregister-type](#unregister-type)
* [update-in-mv](#update-in-mv)

assoc-in-mv
-------------
Experimental. Similar to clojure.core/assoc-in, but interprets path
  specially for map-and-vector-style data, as used in
  hydration. Non-numeric keys descend maps as in assoc-in, but map
  across vectors. If any levels do not exist, vectors will be created
  if the corresponding key is zero; an exception will be thrown if the
  corresponding key is numeric but non-zero; and a map will be created
  otherwise.
```
in:  (-> {:box-collider [{}
                         {}]}
       (assoc-in-mv [:box-collider :center] [0.5 0.5 0.5]))

out: {:box-collider [{:center [0.5 0.5 0.5]}
                     {:center [0.5 0.5 0.5]}]}


in:  (-> nil
       (assoc-in-mv [:box-collider 0 :center] [0.5 0.5 0.5]))

out: {:box-collider [{:center [0.5 0.5 0.5]}]}
```

deep-merge-mv
-------------
Experimental. Deep merge of two or more map-and-vector-style
  structures m, such as those used in hydration. 
```
in:  (deep-merge-mv
       {:box-collider [{}]}
       {:box-collider [{:center [4 5 6]}
                       {:center [7 8 9]}]})

out: {:box-collider [{:center [4 5 6]} {:center [7 8 9]}]}


in:  (deep-merge-mv
       {:box-collider [{:extents [0 0 0]
                        :center [1 2 3]}]}
       {:box-collider [{:center [4 5 6]}
                       {:center [7 8 9]}]})

out: {:box-collider [{:extents [0 0 0],
                    :center [4 5 6]}
                   {:center [7 8 9]}]}
```

dehydrate
-------------
Converts Unity object (x) to Clojure data. 

Aspires to be idempotent with hydrate, ie, 
```
(let [c (comp dehydrate hydrate)]
  (= (c spec) (c (c spec))))
```

hydrate
-------------
Constructs object from Clojure data (spec). Interpretation of spec depends
 on context and type-flag, if present.

* spec - Clojure data specifying construction of object for some type
  registered with hydration
* type-flag - Forces interpretation of spec to particular type
  registered with hydration

Aspires to be idempotent with dehydrate, ie, 
```
(let [c (comp dehydrate hydrate)]
  (= (c spec) (c (c spec))))
```

populate!
-------------
Mutates object inst to conform to spec. Interpretation of spec
  depends on context and type-flag, if present.

* inst - Object instance to be mutated 

* spec - Specifies aspects of inst to set, should work like spec for
  hydrate but without instantiation.

* type-flag - Forces interpretation of spec to particular type
  registered with hydration

register-type
-------------
Registers type for hydration.

* type-or-typesym - type to be registered, or symbol naming type to be registered.
* option-map - unstable feature currently used for hydration development.

select-paths-mv
-------------
Experimental. Takes slices through map-and-vector-style
  structure m.

unregister-type
-------------
Removes a type from hydration, if it is registered.

* type-or-typesym - type to be removed from hydration

update-in-mv
-------------
Experimental. Similar to clojure.core/update-in, but interprets
  path specially for map-and-vector-style data, as used in
  hydration. Non-numeric keys descend maps as in update-in, but map
  across vectors. If any levels do not exist, vectors will be created
  if the corresponding key is zero; an exception will be thrown if the
  corresponding key is numeric but non-zero; and a map will be created
  otherwise.
```
in:  (-> {:box-collider [{:center [0 0 0]}
                         {:center [1 1 1]}]}
       (update-in-mv [:box-collider :center 1] inc))

out: {:box-collider [{:center [0 1 0]}
                     {:center [1 2 1]}]}
```