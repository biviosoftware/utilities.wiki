### Saltstack

I'm finding Salt to be a pain. For example, compare this:

```yaml
/etc/login.defs:
  file.replace:
    - pattern: "^#\\s*CREATE_HOME.*"
    - repl: CREATE_HOME no
```

with

```
file_replace '^#\s*CREATE_HOME.*' 'CREATE_HOME no' /etc/login.defs
```

where you implement file_replace as follows:

```bash
file_replace() {
    perl -pi -e "s{$1}{$2}" "$3"
}
```

The [actual implementation](https://github.com/saltstack/salt/blob/eb6773823bd15188fc2592e7afaaa045572026f2/salt/states/file.py#L2747) of Salt's `file.replace` is substantially longer and more complex. The fact that the state module `file.py` is 5,020 lines of code indicates a real problem to me.

#### Specific Issues

* Unlike RPMs, when you remove a `file.managed`, you have to replace with `file.absent` so the file gets deleted the next time.
* Like RPMs, there's no "undo edit". You have to code that yourself.
* service.running does not handle docker well. The container may start fine, but get an error later. service.running thinks everything is fine, but it isn't.
* It remounts NFS partitions constantly. See saltstack/salt#18630
* Setting user.present.creathome False is broken on Fedora in the stable release. Fixed in saltstack/salt#28726 but you have to modify /etc/login.defs in the stable release and what's on Fedora.
* Passing `context` is painful unless you create a dictionary of values. See [jupyterhub/init.sls](https://github.com/biviosoftware/salt-conf/blob/7c55eeeff295ccde71a4cc5d35b5147fcfe4cf47/srv/salt/jupyterhub/init.sls#L5)
* The pillars and grains are not updated automatically so you have to call saltutil.refresh_pillar AND saltutil.sync_all. Encapsulated this in [minion/init.sls](https://github.com/biviosoftware/salt-conf/blob/20570d3de26a887bbb0e7eef6d1ecb7d00a94615/srv/salt/minion/init.sls#L1)
* Not clear what to do about building things like docker images on the client. When do you rebuild? Need to think about dependencies.
* Syntax is far too long:
```yaml
/foo/bar:
  file.directory:
    - makedirs: True
    - user: root
    - group: root
    - mode: 750
```
which should be `mkdir -m 750 -p /foo/bar`. These two commands are identical, because `-p` doesn't do anything (or fail) when the directory exists.
* You need a "reactor" to initialize the minion properly. See [minion start reactor](https://docs.saltstack.com/en/latest/topics/reactor/index.html#minion-start-reactor)
* systemd needs to be reloaded whenever a unit file changes so you have to write:
```
jupyterhub:
  service.running:
    - enable: True
    # onchanges is subtle. It doesn't run the state if there are no changes.
    # watch runs if there are changes OR if the watched state returns True
    # (it acts like require in this case). We want the server to be
    # running always when salt runs so it has to be watch.
    - watch:
      - file: {{ zz.host_config }}
      - file: {{ zz.systemd_service }}
      - cmd: jupyterhub-image
```
Understanding the difference between onchanges and watch is unclear. The doc say watch is deprecated in favor of onchanges, but that's not true. You wan this state to run even if there are no changes.