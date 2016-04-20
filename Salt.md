### Saltstack

#### Issues

* Unlike RPMs, when you remove a `file.managed`, you have to replace with `file.absent` so the file gets deleted the next time.
* Like RPMs, there's no "undo edit". You have to code that yourself.
