# Practice — Memory

1. Run `free -h` on your Linux machine. Identify: total RAM, used, and available. Explain in your own words why "free" and "available" differ.
2. Write a small C program that intentionally causes a stack overflow via infinite recursion. Compile, run, observe the crash.
3. Write a small C program with a heap memory leak (`malloc` without `free`, in a loop). Run it while watching `htop` — observe memory climbing.
4. Fix the leak by adding `free()`, rerun, confirm memory stays flat.
5. In Python (or your language of choice), create a memory-leak-like scenario using a growing global list, and explain why the garbage collector *can't* fix it.
6. Research: run `cat /proc/self/status | grep Vm` on Linux — identify what `VmRSS` (resident set size) means vs `VmSize` (virtual size).

✅ Done? Move to `09-Storage`.
