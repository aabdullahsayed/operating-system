# Profiling

## What is it?
Measuring **where time/resources are actually spent inside your code** — which functions, which lines — rather than just knowing "the app is slow" from the outside.

## Why care?
Optimizing the wrong part of your code wastes time. Profiling tells you exactly which 5% of code is consuming 80% of the runtime (classic Pareto pattern in performance work).

## Python profiling
```bash
python3 -m cProfile -s cumulative myscript.py
```
Shows a table of every function called, sorted by cumulative time — instantly reveals your hot path.

For line-by-line detail on a specific function:
```bash
pip install line_profiler --break-system-packages
kernprof -l -v myscript.py
```

## Node.js profiling
```bash
node --prof app.js
# ... generate load ...
node --prof-process isolate-*-v8.log > processed.txt
```
Or use Chrome DevTools (`node --inspect`) → Performance tab → record → visual flame graph.

## Java profiling
```bash
jstack <pid>                 # thread dump — see what every thread is doing right now
async-profiler -d 30 -f flamegraph.html <pid>   # flame graph over 30 seconds
```

## C/C++ profiling
```bash
gcc -pg myprogram.c -o myprogram    # compile with profiling instrumentation
./myprogram
gprof myprogram gmon.out             # analyze results

# Or, more modern:
perf record ./myprogram
perf report
```

## Reading a flame graph (universal concept across languages)
- **Width** of a bar = time spent in that function (including its children).
- **Height** = call stack depth (who called whom).
- Wide bars near the top = your biggest optimization opportunities.

## Practical example
An API endpoint takes 800ms. `cProfile` reveals 700ms is spent in a single `json.dumps()` call serializing a huge nested object — the fix isn't "add more servers," it's "don't serialize unnecessary fields," found only through profiling, not guessing.
