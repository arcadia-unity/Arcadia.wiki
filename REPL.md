One of Arcadia's most exciting features is its ability to livecode Unity. This is enabled by Clojure which, as a member of the Lisp family of programming languages, is designed with a Read Evaluate Print Loop (or REPL) in mind. The function of a REPL is to

1. **Read incoming source code**, turning text into expressions
2. **Evaluate new expressions**, producing values, creating new functions, or effecting the state of the application
3. **Print the results** back to the programmer
4. **Loop** back to the first step, waiting for more code

The evaluated code can be as large as a whole file, or as small as an individual expression. The REPL is used to incrementally sculpt your game while developing it, to query the state of things while debugging, to put on livecoding performances, and much more.

Arcadia includes two REPL servers: [Clojure's standard socket server](https://clojure.org/reference/repl_and_main#_launching_a_socket_server) provided by the `clojure.core.server` namespace listening on port 37220, and a basic implementation of an [nREPL server](https://nrepl.xyz/nrepl/index.html) listening on port 3722. The socket server is simple and easy to integrate into new environments while nREPL is somewhat more involved but has more tooling built for it in the Clojure ecosystem.

The nREPL current implementation is very basic and only supports evaluation, so the IDE-like features of e.g. [cider](https://github.com/clojure-emacs/cider) will not work. Furthermore, Arcadia's breakpoint system currently only works with the socket server REPL and not nREPL.

### Editor Integration

#### Emacs

There are (at least) two routes to Emacs integration.

##### cider via nREPL

Arcadia's nREPL implementation usable from [cider](https://github.com/clojure-emacs/cider), though many of the more advanced IDE-like features are not yet supported. 

1. [Install cider normally](https://github.com/clojure-emacs/cider#installation).
2. Follow the instruction to [connect to a running nREPL server](https://github.com/clojure-emacs/cider#connect-to-a-running-nrepl-server), providing `localhost` as the host and 3722 as the port.

##### monroe via nREPL
Some success has been had using [monroe](https://github.com/sanel/monroe), where all the functionality described in the monroe README works well, such as "describe symbol at point" and even "jump to definition", when using a hack as described below.

1. Install the [monroe package](https://github.com/sanel/monroe/), making sure to follow all the installation steps.
2. Use `M-x monroe` and connect to `localhost:3722`.
3. _(Optional)_ To get `M-.` (jump to source) working, you need to add the following to your `.emacs` or `init.el` file: https://gist.github.com/Saikyun/95c074961580ba39a328482d563a22e3
3.1 Change the path on line 23 to your own arcadia source path.
4. _(Optional)_ Change the default host using `M-x customize-group RET monroe RET` to `localhost:3722`

##### inf-clojure via socket-repl

1. Install the [inf-clojure package](https://github.com/clojure-emacs/inf-clojure), and follow the instructions on its repo for activating it for Clojure files.
2. Place the following snippet in your `.emacs` file, `.init` file, or wherever else it's likely to be evaluated on Emacs startup.

```elisp
(require 'inf-clojure)

(defcustom arcadia-repl-port 37220
  "Port to connect to Arcadia repl.")

(defun arcadia-repl ()
  "Attempts to connect to a running Arcadia instance over the Arcadia socket-repl."
  (interactive)
  (inf-clojure-connect "localhost" arcadia-repl-port))


;; inf-clojure's argslists eldoc support spams the Arcadia repl
;; and slows down Emacs. This (removable) empty wrapper function is a
;; quick kludge to disable it.
(defun arcadia-inf-clojure-eldoc-setup-wrapper (orig-fun &rest args)
  )

;; hack that disables eldoc for inf-clojure.
(advice-add 'inf-clojure-eldoc-setup :around #'arcadia-inf-clojure-eldoc-setup-wrapper)
```
3. With this in place, type `M-x arcadia-repl` to connect via an `inf-clojure` REPL once Arcadia is running in Unity. Most `inf-clojure` commands should work as normal.

#### Vim

Arcadia's nREPL implementation is usable from [vim-fireplace](https://github.com/tpope/vim-fireplace)

1. [Install vim-fireplace](https://github.com/tpope/vim-fireplace#installation), skipping the setup of cider-nrepl
2. Start editing a Clojure file
3. Use the `:Connect` command and provide `localhost` as the host and 3722 as the port

#### Atom

Arcadia's nREPL implementation is usable from [proto-repl](https://atom.io/packages/proto-repl). 

1. Install the [`proto-repl`](https://atom.io/packages/proto-repl) and [`ink`](https://atom.io/packages/ink) packages.
2. In the `proto-repl` settings, uncheck Enable Completions and Refresh On Repl Start. These do not work with Arcadia yet.
3. Restart Atom for the changes to take effect
4. Connect to Arcadia with the `Proto Repl: Remote Nrepl Connection` command, using 3722 as the port and leaving the host as `localhost` (the default)

#### Command Line

In the absence of an editor the socket server REPL is usable from the command line via telnet

```
$ telnet localhost 37220
Trying ::1...
Connected to localhost.
Escape character is '^]'.
user=>
```