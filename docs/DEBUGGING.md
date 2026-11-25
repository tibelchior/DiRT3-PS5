# Debugging on the console

## The log

`<data>/dirt3.log` holds errors, crash reports and one `game folder` line by default. For a full log
create an empty file `verbose` in the data folder. The previous run's log is kept as `dirt3.prev.log`.
To keep the console quick, the log is written to the file as lines arrive for the first 30 seconds and
every 30 seconds after that, and at once when a crash or fatal error is reported. A title closed from the
console's menu can lose up to its last 30 seconds of log; a crash report is never lost.

`boot.txt` in the data folder records how far start-up got; read it first when the title does not start.

## Naming a crash

A crash report prints `crash at rip <host address>` and `crash_handler is at <address>`. The difference
between that `crash_handler` address and the one in the linked ELF is the load slide:

```bash
# in the build container (the volume name is the one build.sh uses)
docker run --rm -v dirt2ps5-build-data:/build dirt3ps5-build bash -lc '
E=/build/game-dirt3/ps5-obj/title/llvm-pie.elf
llvm-nm -C $E | grep crash_handler          # ELF address of crash_handler
printf "slide = %x\n" $((0x<crash_handler from the log> - 0x<crash_handler from nm>))
llvm-symbolizer -C -f -s -e $E 0x$(printf "%x" $((0x<rip from the log> - 0x<slide>)))'
```

Lifted functions are named after the game's addresses (`f_006D2600` is the code at `0x006D2600` in
`dirt3_game.exe`); the generated C for it is in the source tree under `generated/src`. `[rt] CRASH …
guest 0x0000000C` means the game read address 0xC, usually a NULL object pointer: look at the
function's callers in the stack addresses of the report.

`ps5/symbolize_log.sh` does the same for a whole log written with the `profile` switch.
