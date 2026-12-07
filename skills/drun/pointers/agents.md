## drun

Load and follow the installed `drun` skill whenever drun, xdrun, or any `.drun`
path appears — `.drun/spec.drun`, `.drun/scripts/...`, an `xdrun` command, a
task in a drun spec — and whenever the request is phrased as adding, changing,
or running a repository task, whatever the task itself does. Load it before
editing automation or suggesting commands, not after. It covers how to add and
change tasks and how a task's step should run.

Drun is the language (files end in `.drun`); `xdrun` is the CLI that runs it.
Run tasks with `xdrun <task>`, never `drun <task>`.
