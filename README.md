# net-anything CI trial

Checks that a recording made by [net-anything](https://github.com/Esquetta/net-anything) on one machine gates on other machines.

The app is net-anything's built-in fixture app. Its `/host` page prints the name of the machine it runs on, as many app footers do. `.netanything/` was recorded on a Windows developer machine; the workflow installs net-anything from source and runs the gate on fresh Windows and Linux runners, whose machine names differ.

Each run does two things:

1. `net-anything gate` must pass: the machine name is scrubbed on every machine.
2. With the page printing a name that is not the runner's, the gate must fail: only the gating machine's own name is scrubbed.
