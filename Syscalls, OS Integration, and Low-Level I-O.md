# Syscalls, OS Integration, and Low-Level I-O

Priority: #niche

Related: [[Golang Expert Map]], [[cgo and Foreign Function Interfaces]], [[Networking and Distributed Systems]], [[Go Runtime Internals]]

## Mastery Areas

- Signals, processes, and OS-level lifecycle behavior
- File descriptors, sockets, and low-level I/O concepts
- Platform-specific behavior and portability concerns
- Polling, blocking, and interaction with the runtime
- When Go abstractions are enough and when OS details matter

## You Should Be Able To

- Reason about how Go programs interact with the operating system.
- Diagnose process, signal, or descriptor-related issues when abstractions leak.
- Know when platform-specific behavior becomes part of the application design.

## To do

- [ ] Study how Go handles Unix signals, subprocesses, and file descriptors.
- [ ] Build a small program that handles graceful signal-driven shutdown.
- [ ] Create a note on blocking I/O, sockets, and how the runtime participates.
- [ ] Compare the behavior of one example across Linux and another target if possible.
- [ ] Document when low-level OS details matter in typical Go backend work.

## Real Life Project

Build a process supervisor or socket-based service that manages signals, subprocesses, and file descriptors correctly under shutdown and restart scenarios.

## References

- `os/signal` docs: https://pkg.go.dev/os/signal
- `syscall` docs: https://pkg.go.dev/syscall
- `os/exec` docs: https://pkg.go.dev/os/exec
- Go runtime docs: https://pkg.go.dev/runtime
- Book: _Unix Network Programming_ by Stevens, Fenner, and Rudoff
