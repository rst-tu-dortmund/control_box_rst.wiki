## GDB

When debugging with GDB (e.g., within QtCreator or kDevelop),
it might fail due to some real-time event signal in gRPC:

- Signal name: SIG40
- Signal meaning: Real-time event 40

As a workaround you can permit GDB to pass this signal by providing the following custom-configuration to GDB:

```sh
nano ~/.gdbinit
```
Now add the following lines:
```sh
handle SIG34 nostop noprint pass
handle SIG40 nostop noprint pass
```