Arcadia includes its own internal testing framework to deal with code that runs across multiple frames, but Clojure's standard `clojure.test` namespace is perfectly usable as well. Remember to bind `*test-out*` to `*out*` in order to see test results in the REPL and the Unity console.

```clj
(use 'clojure.test)
(binding [*test-out* *out*]
  (run-tests 'your.namespace 'some.other.namespace))
```