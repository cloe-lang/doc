# Installation

After installing Go 1.26+, get the Cloe interpreter.

```shell
go install github.com/cloe-lang/cloe/...@latest
```

To test the installation, write a file `main.cloe` of the content:

```cloe
#!/usr/bin/env cloe

(print "Hello, world!")
```

Finally, run the `cloe` command.

```
cloe main.cloe
```

You will see its output like:

```
Hello, world!
```
