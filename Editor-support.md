# Editor Support

Arcadia exposes a continually-running networked REPL (not nREPL, yet). It can be used from several clients, including the terminal, Emacs, and Sublime Text.

## Terminal

From the terminal, cd to ```Assets/Arcadia/Editor``` and run ```$ ruby repl-client.rb```.

## Emacs

At some point we'll probably write ```arcadia-mode.el```, in the meantime support is via Inferior Lisp. The simplest way to get started is by evaluating the following forms in Emacs lisp:

```lisp
(defcustom arcadia-repl-command "ruby repl-client.rb"
  "Command to use for the Arcadia REPL into Unity.")

(defun arcadia-repl ()
  "Start repl"
  (interactive)
  (run-lisp arcadia-repl-command))
```

Then from ```Assets/Clojure/Editor``` run ```M-x arcadia-repl```. 

## Sublime
Please see see [https://github.com/arcadia-unity/repl-sublimetext](https://github.com/arcadia-unity/repl-sublimetext).