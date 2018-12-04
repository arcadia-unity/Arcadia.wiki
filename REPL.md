One of Arcadia's most exciting features is it's ability to livecode Unity. This is enabled by Clojure which, as a member of the Lisp family of programming languages, is designed with a Read Evaluate Print Loop (or REPL) in mind. The function of a REPL is to

1. **Read incoming source code**, turning text into expressions
2. **Evaluate new expressions**, producing values, creating new functions, or effecting the state of the application
3. **Print the results** back to the programmer
4. **Loop** back to the first step, waiting for more code

The evaluated code can be as large as a whole file, or as small as an individual expression. The REPL is used to incrementally sculpt your game while developing it, to query the state of things while debugging, to put on livecoding performances, and much more.

Arcadia includes two REPL servers: [Clojure's standard socket server](https://clojure.org/reference/repl_and_main#_launching_a_socket_server) provided by the `clojure.core.server` namespace listening on port 5555, and a basic implementation of an [nREPL server](https://nrepl.xyz/nrepl/index.html) listening on port 9999. The socket server is simple and easy to integrate into new environments while nREPL is somewhat more involved but has more tooling built for it in the Clojure ecosystem.

The nREPL current implementation is very basic and only supports evaluation, so the IDE-like features of e.g. [cider](https://github.com/clojure-emacs/cider) will not work. Furthermore, Arcadia's breakpoint system currently only works with the socket server REPL and not nREPL.

#### Editor Integration

##### Emacs

_this is out of date_

[Emacs support](https://github.com/arcadia-unity/arcadia-dot-el) uses the included Ruby and Node REPL clients.

##### Atom

Arcadia's nREPL implementation is usable from [proto-repl](https://atom.io/packages/proto-repl). 

1. Install the [`proto-repl`](https://atom.io/packages/proto-repl) and [`ink`](https://atom.io/packages/ink) packages.
2. In the `proto-repl` settings, uncheck Enable Completions and Refresh On Repl Start. These do not work with Arcadia yet.
3. Restart Atom for the changes to take effect
4. Connect to Arcadia with the `Proto Repl: Remote Nrepl Connection` command, using 9999 as the port.

##### Command Line

In the absence of an editor the socket server REPL is usable from the command line via telnet

```
$ telnet localhost 5555
Trying ::1...
Connected to localhost.
Escape character is '^]'.
user=>
```

#### Under the Hood

_this is out of date_

Arcadia includes two REPLs, the standard TCP Clojure socket REPL provided by the `clojure.core.server` namespace listening on port 5555, and a custom UDP socket REPL listening on port 11211\. _It does not use nREPL_, so tools expecting an nREPL endpoint (e.g. [cider](https://github.com/clojure-emacs/cider)) will not work.

The protocol of the UDP REPL aims to be straightforward:

1. The REPL runs inside of Unity on a separate thread
2. It expects strings of valid Clojure code over UDP on port 11211
3. When new code is received, it is placed in a queue
4. Meanwhile, on a regular interval, the contents of the queue are evaluated on the _main thread_
5. The results of the evaluation are sent back over the socket

##### The Two REPLs

_this is out of date_

The presence of two REPLs is the result of history and resources. Arcadia predates the Clojure `clojure.core.server` implementation, so we've had a UDP REPL solution since the very beginning. UDP is an attractive approach because it is not *connection oriented*, meaning each REPL interaction is self-contained and no long-term connection to Unity is maintained by your editor. This avoid complications that arise when Unity restarts the Mono VM to compile new files or enter play mode. The trade off is that UDP message size is limited, and that size limit varies on different platforms. Trying to print out especially large results will result in a `Message too long` exception that can be problematic.

The TCP server presents the exact opposite tradeoff: it maintains a persistent connection between Unity and the editor, so there is no message size limit (messages are streamed over the socket), but when Unity restarts the VM things can go wrong. In the best case, you have to reconnect your REPL, and in the worst case Unity will actually hang.

Work was started on a solution to reconcile the two REPLs: the so-called [REPL Proxy Server](https://github.com/arcadia-unity/Arcadia/tree/repl-proxy). The idea is to run a server in a separate Mono process *outside of Unity* and thus immune to its restarts that would act as a middle-point between your editor and Unity. Your editor would connect to the REPL Proxy Server which would never reset, and the REPL Proxy Server would copy data between your editor and Unity while dealing gracefully with Unity's VM restarts. The server was built and confirmed working on macOS, but encountered problems on Windows and Linux. The core team does not have the resources to do deep multiplatform debugging, but PRs are always welcome.