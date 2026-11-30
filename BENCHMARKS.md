# Benchmarks

All benchmarks were computed on macOS (Apple M3 Max 16, 128 GB) with the following tool versions:

- [Pyrefly](https://pypi.org/project/pyrefly/) 1.4.0
- [Pyright](https://www.npmjs.com/package/pyright) 1.1.414
- [mypy](https://pypi.org/project/mypy/) 2.4.0
- [ty](https://pypi.org/project/ty/) 0.0.114
- [Zuban](https://pypi.org/project/zuban/) 0.10.2

Benchmark performance may vary across operating systems, and from project to project. This document
includes benchmarks from a variety of projects to provide a representative example of real-world
usage: [Black](https://github.com/psf/black), [discord.py](https://github.com/Rapptz/discord.py),
[Home Assistant](https://github.com/home-assistant/core), [isort](https://github.com/pycqa/isort),
[Jinja](https://github.com/pallets/jinja), [pandas](https://github.com/pandas-dev/pandas),
[pandas-stubs](https://github.com/pandas-dev/pandas-stubs),
[Prefect](https://github.com/PrefectHQ/prefect), [PyTorch](https://github.com/pytorch/pytorch),
[HTTPX](https://github.com/encode/httpx), [NumPy](https://github.com/numpy/numpy),
[FastAPI](https://github.com/fastapi/fastapi), [SQLAlchemy](https://github.com/sqlalchemy/sqlalchemy),
[Rich](https://github.com/Textualize/rich), [Django](https://github.com/django/django),
[SymPy](https://github.com/sympy/sympy), [OpenAI Python SDK](https://github.com/openai/openai-python),
and [pytest](https://github.com/pytest-dev/pytest).

For instructions on running the benchmarks, see
[`ty_benchmark/README.md`](https://github.com/astral-sh/ruff/blob/504457130a2183e9f0c6f4e92ce1c43e970b70ca/scripts/ty_benchmark/README.md).

## CLI

CLI checks use each checker's default worker settings.

```text
black
-----

Benchmark 1: ty
  Time (mean ± σ):      55.6 ms ±   1.5 ms    [User: 343.8 ms, System: 29.3 ms]
  Range (min … max):    52.7 ms …  58.5 ms    37 runs
  Memory (peak RSS):  128.0 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     127.1 ms ±   1.7 ms    [User: 484.7 ms, System: 43.0 ms]
  Range (min … max):   123.8 ms … 130.1 ms    19 runs
  Memory (peak RSS):  159.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     921.0 ms ±   6.9 ms    [User: 875.7 ms, System: 124.9 ms]
  Range (min … max):   906.9 ms … 932.0 ms    10 runs
  Memory (peak RSS):  198.7 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      1.663 s ±  0.012 s    [User: 3.257 s, System: 0.118 s]
  Range (min … max):    1.647 s …  1.689 s    10 runs
  Memory (peak RSS):  427.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     143.8 ms ±   2.0 ms    [User: 470.4 ms, System: 24.5 ms]
  Range (min … max):   140.0 ms … 146.7 ms    17 runs
  Memory (peak RSS):   79.4 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    2.29 ± 0.07 times faster than Pyrefly
    2.59 ± 0.08 times faster than Zuban
   16.57 ± 0.45 times faster than mypy
   29.93 ± 0.81 times faster than Pyright

-------------------------------------------------------------------------------

discord.py
----------

Benchmark 1: ty
  Time (mean ± σ):      89.3 ms ±   3.0 ms    [User: 932.4 ms, System: 68.3 ms]
  Range (min … max):    85.5 ms … 100.6 ms    24 runs
  Memory (peak RSS):  206.4 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     173.4 ms ±   4.5 ms    [User: 1163.6 ms, System: 56.4 ms]
  Range (min … max):   168.0 ms … 179.6 ms    15 runs
  Memory (peak RSS):  217.2 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      2.086 s ±  0.012 s    [User: 2.054 s, System: 0.131 s]
  Range (min … max):    2.071 s …  2.113 s    10 runs
  Memory (peak RSS):  279.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      3.986 s ±  0.014 s    [User: 7.760 s, System: 0.210 s]
  Range (min … max):    3.976 s …  4.012 s    10 runs
  Memory (peak RSS):  778.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     356.5 ms ±   3.5 ms    [User: 1039.1 ms, System: 37.0 ms]
  Range (min … max):   349.6 ms … 360.1 ms    10 runs
  Memory (peak RSS):  103.6 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.94 ± 0.08 times faster than Pyrefly
    3.99 ± 0.14 times faster than Zuban
   23.37 ± 0.80 times faster than mypy
   44.67 ± 1.52 times faster than Pyright

-------------------------------------------------------------------------------

homeassistant
-------------

Benchmark 1: ty
  Time (mean ± σ):      1.683 s ±  0.023 s    [User: 20.282 s, System: 3.593 s]
  Range (min … max):    1.649 s …  1.714 s    10 runs
  Memory (peak RSS):  3,301 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):      2.303 s ±  0.031 s    [User: 24.094 s, System: 1.844 s]
  Range (min … max):    2.253 s …  2.347 s    10 runs
  Memory (peak RSS):  3,031 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     52.028 s ±  0.457 s    [User: 49.512 s, System: 6.449 s]
  Range (min … max):   51.702 s … 53.104 s    10 runs
  Memory (peak RSS):  4,189 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):    126.940 s ±  7.192 s    [User: 233.960 s, System: 4.819 s]
  Range (min … max):  118.428 s … 143.075 s    10 runs
  Memory (peak RSS):  4,208 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      7.454 s ±  0.063 s    [User: 24.984 s, System: 1.305 s]
  Range (min … max):    7.322 s …  7.534 s    10 runs
  Memory (peak RSS):  1,943 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.37 ± 0.03 times faster than Pyrefly
    4.43 ± 0.07 times faster than Zuban
   30.91 ± 0.51 times faster than mypy
   75.42 ± 4.40 times faster than Pyright

-------------------------------------------------------------------------------

isort
-----

Benchmark 1: ty
  Time (mean ± σ):      52.5 ms ±   1.5 ms    [User: 159.3 ms, System: 15.5 ms]
  Range (min … max):    50.4 ms …  60.0 ms    39 runs
  Memory (peak RSS):   83.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     105.5 ms ±   2.0 ms    [User: 267.5 ms, System: 32.4 ms]
  Range (min … max):   102.6 ms … 109.2 ms    23 runs
  Memory (peak RSS):  103.7 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     454.6 ms ±   3.2 ms    [User: 414.4 ms, System: 61.4 ms]
  Range (min … max):   447.6 ms … 458.5 ms    10 runs
  Memory (peak RSS):  120.3 MiB

Benchmark 4: Pyright
  Time (mean ± σ):      1.629 s ±  0.011 s    [User: 2.989 s, System: 0.083 s]
  Range (min … max):    1.617 s …  1.653 s    10 runs
  Memory (peak RSS):  293.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      66.0 ms ±   1.4 ms    [User: 228.0 ms, System: 16.8 ms]
  Range (min … max):    63.2 ms …  68.5 ms    33 runs
  Memory (peak RSS):   55.8 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.26 ± 0.04 times faster than Zuban
    2.01 ± 0.07 times faster than Pyrefly
    8.66 ± 0.26 times faster than mypy
   31.04 ± 0.93 times faster than Pyright

-------------------------------------------------------------------------------

jinja
-----

Benchmark 1: ty
  Time (mean ± σ):      40.5 ms ±   1.0 ms    [User: 201.1 ms, System: 17.2 ms]
  Range (min … max):    38.7 ms …  43.7 ms    46 runs
  Memory (peak RSS):   93.0 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     104.1 ms ±   1.4 ms    [User: 261.7 ms, System: 34.8 ms]
  Range (min … max):   101.6 ms … 106.8 ms    23 runs
  Memory (peak RSS):  115.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     549.0 ms ±   9.1 ms    [User: 515.0 ms, System: 70.7 ms]
  Range (min … max):   541.9 ms … 573.4 ms    10 runs
  Memory (peak RSS):  136.7 MiB

Benchmark 4: Pyright
  Time (mean ± σ):      1.178 s ±  0.007 s    [User: 2.363 s, System: 0.082 s]
  Range (min … max):    1.166 s …  1.186 s    10 runs
  Memory (peak RSS):  317.7 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      84.2 ms ±   1.6 ms    [User: 303.7 ms, System: 17.7 ms]
  Range (min … max):    81.2 ms …  88.9 ms    27 runs
  Memory (peak RSS):   60.7 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    2.08 ± 0.07 times faster than Zuban
    2.57 ± 0.07 times faster than Pyrefly
   13.55 ± 0.41 times faster than mypy
   29.07 ± 0.76 times faster than Pyright

-------------------------------------------------------------------------------

pandas
------

Benchmark 1: ty
  Time (mean ± σ):     266.9 ms ±   6.5 ms    [User: 3307.4 ms, System: 204.2 ms]
  Range (min … max):   257.6 ms … 277.3 ms    10 runs
  Memory (peak RSS):  569.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     888.1 ms ±  27.7 ms    [User: 8567.9 ms, System: 145.8 ms]
  Range (min … max):   818.8 ms … 905.8 ms    10 runs
  Memory (peak RSS):  570.3 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     10.469 s ±  0.040 s    [User: 10.419 s, System: 0.581 s]
  Range (min … max):   10.415 s … 10.547 s    10 runs
  Memory (peak RSS):  923.7 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):     15.790 s ±  0.102 s    [User: 24.782 s, System: 0.625 s]
  Range (min … max):   15.624 s … 15.981 s    10 runs
  Memory (peak RSS):  2,360 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      1.409 s ±  0.006 s    [User: 3.555 s, System: 0.102 s]
  Range (min … max):    1.397 s …  1.420 s    10 runs
  Memory (peak RSS):  306.8 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    3.33 ± 0.13 times faster than Pyrefly
    5.28 ± 0.13 times faster than Zuban
   39.23 ± 0.97 times faster than mypy
   59.16 ± 1.50 times faster than Pyright

-------------------------------------------------------------------------------

pandas-stubs
------------

Benchmark 1: ty
  Time (mean ± σ):      60.9 ms ±   1.5 ms    [User: 280.3 ms, System: 41.1 ms]
  Range (min … max):    57.6 ms …  64.8 ms    35 runs
  Memory (peak RSS):  150.8 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     196.0 ms ±   1.5 ms    [User: 696.0 ms, System: 68.7 ms]
  Range (min … max):   193.7 ms … 199.0 ms    13 runs
  Memory (peak RSS):  274.3 MiB

Benchmark 3: mypy
  Time (mean ± σ):      4.762 s ±  0.045 s    [User: 4.623 s, System: 0.425 s]
  Range (min … max):    4.707 s …  4.832 s    10 runs
  Memory (peak RSS):  615.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      2.170 s ±  0.013 s    [User: 4.167 s, System: 0.147 s]
  Range (min … max):    2.157 s …  2.191 s    10 runs
  Memory (peak RSS):  549.1 MiB

Benchmark 5: Zuban
  Time (mean ± σ):     271.0 ms ±   1.9 ms    [User: 624.2 ms, System: 33.0 ms]
  Range (min … max):   267.8 ms … 273.5 ms    10 runs
  Memory (peak RSS):   95.9 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    3.22 ± 0.08 times faster than Pyrefly
    4.45 ± 0.11 times faster than Zuban
   35.60 ± 0.88 times faster than Pyright
   78.14 ± 2.02 times faster than mypy

-------------------------------------------------------------------------------

prefect
-------

Benchmark 1: ty
  Time (mean ± σ):      81.2 ms ±   1.8 ms    [User: 535.5 ms, System: 48.6 ms]
  Range (min … max):    77.2 ms …  85.7 ms    28 runs
  Memory (peak RSS):  216.8 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     271.4 ms ±  10.1 ms    [User: 1933.7 ms, System: 87.9 ms]
  Range (min … max):   258.3 ms … 292.2 ms    10 runs
  Memory (peak RSS):  294.0 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      7.191 s ±  0.092 s    [User: 7.078 s, System: 0.780 s]
  Range (min … max):    7.116 s …  7.417 s    10 runs
  Memory (peak RSS):  837.3 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      2.824 s ±  0.019 s    [User: 5.539 s, System: 0.183 s]
  Range (min … max):    2.801 s …  2.862 s    10 runs
  Memory (peak RSS):  749.2 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     948.1 ms ±   2.5 ms    [User: 1404.3 ms, System: 56.5 ms]
  Range (min … max):   944.5 ms … 952.8 ms    10 runs
  Memory (peak RSS):  224.4 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    3.34 ± 0.14 times faster than Pyrefly
   11.68 ± 0.26 times faster than Zuban
   34.79 ± 0.79 times faster than Pyright
   88.59 ± 2.23 times faster than mypy

-------------------------------------------------------------------------------

pytorch
-------

Benchmark 1: ty
  Time (mean ± σ):     987.9 ms ± 120.7 ms    [User: 12172.4 ms, System: 1116.9 ms]
  Range (min … max):   927.4 ms … 1311.2 ms    10 runs
  Memory (peak RSS):  1,522 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):      1.205 s ±  0.015 s    [User: 14.735 s, System: 0.293 s]
  Range (min … max):    1.189 s …  1.230 s    10 runs
  Memory (peak RSS):  908.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     25.373 s ±  0.057 s    [User: 25.604 s, System: 0.708 s]
  Range (min … max):   25.295 s … 25.455 s    10 runs
  Memory (peak RSS):  1,845 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):     74.008 s ±  1.512 s    [User: 129.838 s, System: 2.101 s]
  Range (min … max):   72.061 s … 77.481 s    10 runs
  Memory (peak RSS):  4,179 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      3.464 s ±  0.020 s    [User: 14.275 s, System: 0.375 s]
  Range (min … max):    3.435 s …  3.502 s    10 runs
  Memory (peak RSS):  752.5 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.22 ± 0.15 times faster than Pyrefly
    3.51 ± 0.43 times faster than Zuban
   25.68 ± 3.14 times faster than mypy
   74.92 ± 9.28 times faster than Pyright

-------------------------------------------------------------------------------

httpx
-----

Benchmark 1: ty
  Time (mean ± σ):      52.9 ms ±   3.1 ms    [User: 166.6 ms, System: 19.7 ms]
  Range (min … max):    50.3 ms …  66.5 ms    39 runs
  Memory (peak RSS):   97.7 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     117.9 ms ±   2.5 ms    [User: 238.7 ms, System: 37.8 ms]
  Range (min … max):   115.5 ms … 123.5 ms    20 runs
  Memory (peak RSS):  129.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     901.8 ms ±  10.3 ms    [User: 840.0 ms, System: 145.8 ms]
  Range (min … max):   886.7 ms … 919.9 ms    10 runs
  Memory (peak RSS):  190.2 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):     950.0 ms ±  12.4 ms    [User: 1849.5 ms, System: 86.2 ms]
  Range (min … max):   937.0 ms … 982.0 ms    10 runs
  Memory (peak RSS):  362.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     104.8 ms ±   1.4 ms    [User: 259.2 ms, System: 18.4 ms]
  Range (min … max):   101.7 ms … 106.9 ms    23 runs
  Memory (peak RSS):   66.4 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.98 ± 0.12 times faster than Zuban
    2.23 ± 0.14 times faster than Pyrefly
   17.03 ± 1.03 times faster than mypy
   17.95 ± 1.09 times faster than Pyright

-------------------------------------------------------------------------------

numpy
-----

Benchmark 1: ty
  Time (mean ± σ):     156.1 ms ±   7.0 ms    [User: 884.6 ms, System: 89.0 ms]
  Range (min … max):   145.8 ms … 169.2 ms    16 runs
  Memory (peak RSS):  260.0 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     581.6 ms ±  29.3 ms    [User: 3878.6 ms, System: 100.1 ms]
  Range (min … max):   557.8 ms … 637.3 ms    10 runs
  Memory (peak RSS):  518.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     80.920 s ±  0.615 s    [User: 80.695 s, System: 0.315 s]
  Range (min … max):   79.889 s … 81.920 s    10 runs
  Memory (peak RSS):  642.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):     21.217 s ±  0.079 s    [User: 26.500 s, System: 0.491 s]
  Range (min … max):   21.132 s … 21.345 s    10 runs
  Memory (peak RSS):  1,536 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Root preflight timed out after 600 seconds.

Summary
  ty ran
     3.73 ±  0.25 times faster than Pyrefly
   135.90 ±  6.09 times faster than Pyright
   518.32 ± 23.47 times faster than mypy

-------------------------------------------------------------------------------

fastapi
-------

Benchmark 1: ty
  Time (mean ± σ):      61.2 ms ±   1.4 ms    [User: 288.6 ms, System: 29.0 ms]
  Range (min … max):    59.0 ms …  64.7 ms    35 runs
  Memory (peak RSS):  138.0 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     297.2 ms ±   3.5 ms    [User: 713.6 ms, System: 53.1 ms]
  Range (min … max):   292.8 ms … 304.7 ms    10 runs
  Memory (peak RSS):  193.4 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      1.953 s ±  0.018 s    [User: 1.866 s, System: 0.318 s]
  Range (min … max):    1.936 s …  1.986 s    10 runs
  Memory (peak RSS):  333.8 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      2.216 s ±  0.012 s    [User: 4.155 s, System: 0.153 s]
  Range (min … max):    2.196 s …  2.234 s    10 runs
  Memory (peak RSS):  493.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     191.1 ms ±   2.3 ms    [User: 586.4 ms, System: 32.0 ms]
  Range (min … max):   188.2 ms … 195.6 ms    14 runs
  Memory (peak RSS):   89.2 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    3.12 ± 0.08 times faster than Zuban
    4.85 ± 0.13 times faster than Pyrefly
   31.90 ± 0.79 times faster than mypy
   36.20 ± 0.86 times faster than Pyright

-------------------------------------------------------------------------------

sqlalchemy
----------

Benchmark 1: ty
  Time (mean ± σ):     202.7 ms ±   3.6 ms    [User: 2528.0 ms, System: 146.0 ms]
  Range (min … max):   197.6 ms … 209.9 ms    13 runs
  Memory (peak RSS):  380.2 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     304.0 ms ±   7.3 ms    [User: 2506.4 ms, System: 72.4 ms]
  Range (min … max):   291.3 ms … 318.0 ms    10 runs
  Memory (peak RSS):  298.7 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      3.932 s ±  0.032 s    [User: 3.931 s, System: 0.162 s]
  Range (min … max):    3.894 s …  4.018 s    10 runs
  Memory (peak RSS):  422.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      9.799 s ±  0.076 s    [User: 15.914 s, System: 0.436 s]
  Range (min … max):    9.687 s …  9.903 s    10 runs
  Memory (peak RSS):  1,429 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     660.8 ms ±   4.1 ms    [User: 2308.5 ms, System: 63.6 ms]
  Range (min … max):   654.3 ms … 667.3 ms    10 runs
  Memory (peak RSS):  168.8 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.50 ± 0.04 times faster than Pyrefly
    3.26 ± 0.06 times faster than Zuban
   19.40 ± 0.38 times faster than mypy
   48.35 ± 0.94 times faster than Pyright

-------------------------------------------------------------------------------

rich
----

Benchmark 1: ty
  Time (mean ± σ):      44.9 ms ±   1.8 ms    [User: 304.3 ms, System: 30.0 ms]
  Range (min … max):    41.0 ms …  50.4 ms    44 runs
  Memory (peak RSS):  119.8 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     122.8 ms ±   3.4 ms    [User: 486.1 ms, System: 41.0 ms]
  Range (min … max):   115.1 ms … 127.8 ms    20 runs
  Memory (peak RSS):  133.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      1.209 s ±  0.014 s    [User: 1.148 s, System: 0.190 s]
  Range (min … max):    1.198 s …  1.237 s    10 runs
  Memory (peak RSS):  226.2 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      2.511 s ±  0.008 s    [User: 4.533 s, System: 0.148 s]
  Range (min … max):    2.497 s …  2.520 s    10 runs
  Memory (peak RSS):  498.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     130.2 ms ±   2.3 ms    [User: 531.8 ms, System: 26.2 ms]
  Range (min … max):   125.4 ms … 133.9 ms    19 runs
  Memory (peak RSS):   79.7 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    2.74 ± 0.14 times faster than Pyrefly
    2.90 ± 0.13 times faster than Zuban
   26.94 ± 1.15 times faster than mypy
   55.95 ± 2.31 times faster than Pyright

-------------------------------------------------------------------------------

django
------

Benchmark 1: ty
  Time (mean ± σ):     182.0 ms ±   1.6 ms    [User: 1794.4 ms, System: 576.7 ms]
  Range (min … max):   179.6 ms … 184.7 ms    14 runs
  Memory (peak RSS):  299.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     259.8 ms ±   3.9 ms    [User: 1621.8 ms, System: 441.3 ms]
  Range (min … max):   254.3 ms … 266.2 ms    10 runs
  Memory (peak RSS):  262.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      2.446 s ±  0.018 s    [User: 2.356 s, System: 0.259 s]
  Range (min … max):    2.423 s …  2.489 s    10 runs
  Memory (peak RSS):  324.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      6.931 s ±  0.048 s    [User: 11.601 s, System: 0.462 s]
  Range (min … max):    6.859 s …  6.999 s    10 runs
  Memory (peak RSS):  1,211 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     510.8 ms ±   6.1 ms    [User: 2330.7 ms, System: 135.1 ms]
  Range (min … max):   503.6 ms … 522.3 ms    10 runs
  Memory (peak RSS):  180.1 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.43 ± 0.02 times faster than Pyrefly
    2.81 ± 0.04 times faster than Zuban
   13.44 ± 0.15 times faster than mypy
   38.09 ± 0.43 times faster than Pyright

-------------------------------------------------------------------------------

sympy
-----

Benchmark 1: ty
  Time (mean ± σ):     440.5 ms ±   7.4 ms    [User: 5579.2 ms, System: 591.9 ms]
  Range (min … max):   432.2 ms … 457.2 ms    10 runs
  Memory (peak RSS):  683.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     527.0 ms ±   5.9 ms    [User: 5470.9 ms, System: 124.5 ms]
  Range (min … max):   518.6 ms … 537.1 ms    10 runs
  Memory (peak RSS):  509.3 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      6.645 s ±  0.028 s    [User: 6.713 s, System: 0.229 s]
  Range (min … max):    6.604 s …  6.699 s    10 runs
  Memory (peak RSS):  652.8 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):     30.048 s ±  0.168 s    [User: 42.705 s, System: 0.973 s]
  Range (min … max):   29.701 s … 30.307 s    10 runs
  Memory (peak RSS):  3,323 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      1.230 s ±  0.008 s    [User: 5.165 s, System: 0.134 s]
  Range (min … max):    1.221 s …  1.250 s    10 runs
  Memory (peak RSS):  299.8 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.20 ± 0.02 times faster than Pyrefly
    2.79 ± 0.05 times faster than Zuban
   15.08 ± 0.26 times faster than mypy
   68.21 ± 1.21 times faster than Pyright

-------------------------------------------------------------------------------

openai
------

Benchmark 1: ty
  Time (mean ± σ):     181.7 ms ±   3.2 ms    [User: 1645.9 ms, System: 448.1 ms]
  Range (min … max):   176.0 ms … 188.2 ms    14 runs
  Memory (peak RSS):  307.4 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     464.0 ms ±  11.7 ms    [User: 3734.1 ms, System: 152.2 ms]
  Range (min … max):   446.7 ms … 485.9 ms    10 runs
  Memory (peak RSS):  409.3 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      6.770 s ±  0.034 s    [User: 6.600 s, System: 0.500 s]
  Range (min … max):    6.728 s …  6.834 s    10 runs
  Memory (peak RSS):  651.0 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      8.170 s ±  0.067 s    [User: 12.695 s, System: 0.467 s]
  Range (min … max):    8.015 s …  8.254 s    10 runs
  Memory (peak RSS):  1,424 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     861.1 ms ±   8.9 ms    [User: 2429.3 ms, System: 115.1 ms]
  Range (min … max):   848.4 ms … 874.6 ms    10 runs
  Memory (peak RSS):  209.5 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    2.55 ± 0.08 times faster than Pyrefly
    4.74 ± 0.10 times faster than Zuban
   37.25 ± 0.67 times faster than mypy
   44.95 ± 0.86 times faster than Pyright

-------------------------------------------------------------------------------

pytest
------

Benchmark 1: ty
  Time (mean ± σ):     102.9 ms ±   2.9 ms    [User: 1044.2 ms, System: 80.8 ms]
  Range (min … max):    98.0 ms … 108.7 ms    24 runs
  Memory (peak RSS):  238.8 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     227.2 ms ±  21.9 ms    [User: 1422.4 ms, System: 62.1 ms]
  Range (min … max):   191.5 ms … 252.9 ms    12 runs
  Memory (peak RSS):  246.0 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      2.381 s ±  0.025 s    [User: 2.345 s, System: 0.215 s]
  Range (min … max):    2.361 s …  2.442 s    10 runs
  Memory (peak RSS):  371.8 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      4.574 s ±  0.030 s    [User: 8.547 s, System: 0.250 s]
  Range (min … max):    4.513 s …  4.610 s    10 runs
  Memory (peak RSS):  903.3 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     590.6 ms ±   5.4 ms    [User: 1659.5 ms, System: 59.6 ms]
  Range (min … max):   582.2 ms … 598.7 ms    10 runs
  Memory (peak RSS):  166.5 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    2.21 ± 0.22 times faster than Pyrefly
    5.74 ± 0.17 times faster than Zuban
   23.13 ± 0.69 times faster than mypy
   44.44 ± 1.28 times faster than Pyright
```

## LSP

### Incremental edit

Zuban's server crashed on the incremental edits in discord.py, NumPy, and PyTorch.

```shell
---------------------------------------------------------------------------------------- benchmark 'black': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[black-ty]           11.7800 (1.0)       13.0022 (1.0)       12.0930 (1.0)      0.3931 (1.0)       11.9202 (1.0)      0.4749 (1.0)           2;1  82.6927 (1.0)          10           1
test_incremental_edit[black-zuban]        18.8832 (1.60)      20.8855 (1.61)      19.3794 (1.60)     0.6267 (1.59)      19.2328 (1.61)     0.5062 (1.07)          2;1  51.6012 (0.62)         10           1
test_incremental_edit[black-pyrefly]      86.7763 (7.37)      97.2985 (7.48)      91.4009 (7.56)     3.0032 (7.64)      91.2891 (7.66)     4.0361 (8.50)          2;0  10.9408 (0.13)         10           1
test_incremental_edit[black-pyright]     540.2310 (45.86)    562.2411 (43.24)    549.4405 (45.43)    6.7233 (17.10)    548.0737 (45.98)    8.5098 (17.92)         4;0   1.8200 (0.02)         10           1
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'discord.py': 3 tests -----------------------------------------------------------------------------------------
Name (time in ms)                                  Min                 Max                Mean             StdDev              Median                IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[discord.py-ty]           17.3980 (1.0)       20.1983 (1.0)       18.2678 (1.0)       0.8249 (1.0)       18.0946 (1.0)       0.7763 (1.0)           2;1  54.7412 (1.0)          10           1
test_incremental_edit[discord.py-pyrefly]      72.6280 (4.17)      82.8766 (4.10)      76.5269 (4.19)      3.7789 (4.58)      74.9435 (4.14)      7.2071 (9.28)          4;0  13.0673 (0.24)         10           1
test_incremental_edit[discord.py-pyright]     488.6511 (28.09)    541.3492 (26.80)    517.2384 (28.31)    16.5382 (20.05)    512.2913 (28.31)    22.0510 (28.40)         3;0   1.9333 (0.04)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'homeassistant': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                                     Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[homeassistant-ty]           19.6272 (1.0)       21.4927 (1.0)       20.2283 (1.0)      0.5311 (1.48)      20.0947 (1.0)      0.4807 (1.22)          3;1  49.4356 (1.0)          10           1
test_incremental_edit[homeassistant-pyrefly]      55.8462 (2.85)      85.5288 (3.98)      75.6855 (3.74)     8.0570 (22.42)     76.3312 (3.80)     4.9400 (12.58)         3;1  13.2126 (0.27)         10           1
test_incremental_edit[homeassistant-zuban]        56.2561 (2.87)      57.5430 (2.68)      57.0332 (2.82)     0.3593 (1.0)       57.0851 (2.84)     0.3927 (1.0)           2;0  17.5336 (0.35)         10           1
test_incremental_edit[homeassistant-pyright]     564.8898 (28.78)    580.5012 (27.01)    574.4756 (28.40)    4.9935 (13.90)    573.7045 (28.55)    6.9113 (17.60)         3;0   1.7407 (0.04)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'isort': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[isort-zuban]         5.6747 (1.0)        5.9072 (1.0)        5.7474 (1.0)      0.0701 (1.0)        5.7302 (1.0)      0.0773 (1.0)           2;1  173.9902 (1.0)          10           1
test_incremental_edit[isort-ty]           14.8182 (2.61)      16.3333 (2.77)      15.2569 (2.65)     0.4354 (6.22)      15.2309 (2.66)     0.3997 (5.17)          2;1   65.5439 (0.38)         10           1
test_incremental_edit[isort-pyrefly]      42.7818 (7.54)      57.5799 (9.75)      52.8906 (9.20)     4.5220 (64.55)     54.9351 (9.59)     5.5654 (71.97)         2;0   18.9070 (0.11)         10           1
test_incremental_edit[isort-pyright]     419.7210 (73.96)    429.1457 (72.65)    425.1017 (73.96)    2.9371 (41.93)    424.9466 (74.16)    4.3485 (56.23)         3;0    2.3524 (0.01)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------ benchmark 'jinja': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean             StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[jinja-ty]            8.2408 (1.0)        8.6240 (1.0)        8.3667 (1.0)       0.1261 (1.0)        8.3150 (1.0)       0.1816 (1.01)          2;0  119.5213 (1.0)          10           1
test_incremental_edit[jinja-zuban]        19.9754 (2.42)      20.4125 (2.37)      20.1366 (2.41)      0.1340 (1.06)      20.1239 (2.42)      0.1803 (1.0)           3;0   49.6609 (0.42)         10           1
test_incremental_edit[jinja-pyrefly]      53.2751 (6.46)      67.2008 (7.79)      60.3027 (7.21)      4.5815 (36.34)     59.1167 (7.11)      5.8406 (32.40)         4;0   16.5830 (0.14)         10           1
test_incremental_edit[jinja-pyright]     476.3300 (57.80)    530.7210 (61.54)    503.8855 (60.23)    14.1706 (112.40)   505.3668 (60.78)    11.4062 (63.28)         2;2    1.9846 (0.02)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pandas': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean             StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[pandas-ty]           24.7212 (1.0)       27.0270 (1.0)       25.5223 (1.0)       0.6798 (1.0)       25.3888 (1.0)      0.8064 (1.0)           3;0  39.1815 (1.0)          10           1
test_incremental_edit[pandas-pyrefly]     243.4753 (9.85)     256.9783 (9.51)     248.6074 (9.74)      4.2473 (6.25)     247.6178 (9.75)     6.6526 (8.25)          2;0   4.0224 (0.10)         10           1
test_incremental_edit[pandas-zuban]       251.8713 (10.19)    259.0576 (9.59)     254.0977 (9.96)      2.2326 (3.28)     253.3567 (9.98)     2.0706 (2.57)          2;1   3.9355 (0.10)         10           1
test_incremental_edit[pandas-pyright]     662.6549 (26.81)    701.7632 (25.97)    691.2085 (27.08)    11.6618 (17.15)    695.5558 (27.40)    8.8209 (10.94)         1;1   1.4467 (0.04)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------ benchmark 'prefect': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean             StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[prefect-ty]            6.6319 (1.0)        8.4613 (1.0)        7.1503 (1.0)       0.6711 (1.66)       6.8413 (1.0)       0.5814 (1.18)          2;2  139.8548 (1.0)          10           1
test_incremental_edit[prefect-pyrefly]      51.3062 (7.74)      61.9334 (7.32)      56.2614 (7.87)      3.5354 (8.77)      57.8409 (8.45)      5.8660 (11.88)         4;0   17.7742 (0.13)         10           1
test_incremental_edit[prefect-zuban]       131.5461 (19.84)    132.8311 (15.70)    132.0289 (18.46)     0.4032 (1.0)      131.9307 (19.28)     0.4938 (1.0)           3;0    7.5741 (0.05)         10           1
test_incremental_edit[prefect-pyright]     660.4608 (99.59)    695.6145 (82.21)    680.8583 (95.22)    10.4803 (25.99)    682.6589 (99.78)    14.5401 (29.44)         3;0    1.4687 (0.01)         10           1
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'pytorch': 3 tests ----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[pytorch-ty]            3.4670 (1.0)        4.6697 (1.0)        3.7362 (1.0)      0.3634 (1.0)        3.5724 (1.0)      0.2712 (1.0)           1;1  267.6510 (1.0)          10           1
test_incremental_edit[pytorch-pyrefly]      20.1780 (5.82)      25.2127 (5.40)      22.7988 (6.10)     1.8837 (5.18)      23.4518 (6.56)     3.4646 (12.77)         4;0   43.8619 (0.16)         10           1
test_incremental_edit[pytorch-pyright]     411.6034 (118.72)   420.5795 (90.07)    416.2569 (111.41)   2.2362 (6.15)     416.0866 (116.47)   1.0938 (4.03)          2;2    2.4024 (0.01)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------ benchmark 'httpx': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean             StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[httpx-ty]            5.0818 (1.0)        5.4965 (1.0)        5.3101 (1.0)       0.1236 (1.0)        5.3099 (1.0)       0.2043 (1.09)          3;0  188.3219 (1.0)          10           1
test_incremental_edit[httpx-zuban]         9.5517 (1.88)      11.7660 (2.14)       9.9430 (1.87)      0.6486 (5.25)       9.7386 (1.83)      0.1877 (1.0)           1;1  100.5729 (0.53)         10           1
test_incremental_edit[httpx-pyrefly]      47.6866 (9.38)      57.0288 (10.38)     51.7039 (9.74)      2.8466 (23.03)     52.0920 (9.81)      3.3798 (18.01)         3;0   19.3409 (0.10)         10           1
test_incremental_edit[httpx-pyright]     414.3220 (81.53)    441.5353 (80.33)    426.5495 (80.33)    10.4990 (84.96)    426.0099 (80.23)    20.2930 (108.11)        5;0    2.3444 (0.01)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

--------------------------------------------------------------------------------------------- benchmark 'numpy': 3 tests --------------------------------------------------------------------------------------------
Name (time in ms)                               Min                   Max                  Mean             StdDev                Median               IQR            Outliers      OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[numpy-ty]             15.7368 (1.0)         17.4836 (1.0)         16.4431 (1.0)       0.7065 (1.0)         16.0340 (1.0)      1.3782 (1.0)           3;0  60.8158 (1.0)          10           1
test_incremental_edit[numpy-pyrefly]       330.8268 (21.02)      350.2634 (20.03)      343.7851 (20.91)     6.4024 (9.06)       346.1157 (21.59)    7.2750 (5.28)          3;0   2.9088 (0.05)         10           1
test_incremental_edit[numpy-pyright]     1,171.7334 (74.46)    1,205.3624 (68.94)    1,188.2385 (72.26)    10.2539 (14.51)    1,189.4224 (74.18)    9.2393 (6.70)          3;0   0.8416 (0.01)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'fastapi': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[fastapi-ty]            6.2377 (1.0)        7.0698 (1.0)        6.4678 (1.0)      0.2578 (2.01)       6.4054 (1.0)      0.1424 (1.0)           2;2  154.6111 (1.0)          10           1
test_incremental_edit[fastapi-zuban]         8.3563 (1.34)       8.7793 (1.24)       8.5171 (1.32)     0.1283 (1.0)        8.4884 (1.33)     0.1784 (1.25)          2;0  117.4108 (0.76)         10           1
test_incremental_edit[fastapi-pyrefly]      58.2667 (9.34)      69.4830 (9.83)      65.8294 (10.18)    3.4123 (26.60)     67.0105 (10.46)    4.0596 (28.51)         2;0   15.1908 (0.10)         10           1
test_incremental_edit[fastapi-pyright]     604.3037 (96.88)    621.4753 (87.91)    614.2073 (94.96)    5.5771 (43.48)    614.2024 (95.89)    8.3417 (58.57)         3;0    1.6281 (0.01)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'sqlalchemy': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                                  Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[sqlalchemy-ty]            9.1299 (1.0)       10.8623 (1.0)        9.5627 (1.0)      0.5385 (1.0)        9.3750 (1.0)      0.6502 (1.0)           1;1  104.5725 (1.0)          10           1
test_incremental_edit[sqlalchemy-pyrefly]      56.7484 (6.22)      84.5526 (7.78)      76.4313 (7.99)     7.9762 (14.81)     76.2125 (8.13)     7.9097 (12.16)         2;1   13.0836 (0.13)         10           1
test_incremental_edit[sqlalchemy-zuban]       198.5378 (21.75)    201.8470 (18.58)    199.5849 (20.87)    0.9838 (1.83)     199.1490 (21.24)    1.1792 (1.81)          2;0    5.0104 (0.05)         10           1
test_incremental_edit[sqlalchemy-pyright]     632.0858 (69.23)    647.3986 (59.60)    639.0595 (66.83)    5.6518 (10.49)    640.6409 (68.34)    9.4287 (14.50)         5;0    1.5648 (0.01)         10           1
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'rich': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                            Min                 Max                Mean            StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[rich-ty]            4.6188 (1.0)        4.9679 (1.0)        4.7907 (1.0)      0.1189 (1.0)        4.7907 (1.0)       0.1717 (1.0)           4;0  208.7376 (1.0)          10           1
test_incremental_edit[rich-zuban]        12.7459 (2.76)      14.8288 (2.98)      13.1219 (2.74)     0.6140 (5.17)      12.9070 (2.69)      0.2442 (1.42)          1;1   76.2082 (0.37)         10           1
test_incremental_edit[rich-pyrefly]      20.0278 (4.34)      41.4377 (8.34)      31.1428 (6.50)     7.2154 (60.71)     34.0170 (7.10)     12.2488 (71.35)         4;0   32.1102 (0.15)         10           1
test_incremental_edit[rich-pyright]     433.5527 (93.87)    446.9955 (89.98)    440.7714 (92.01)    4.4355 (37.32)    442.3849 (92.34)     6.2345 (36.32)         3;0    2.2687 (0.01)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'django': 4 tests ------------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean             StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[django-zuban]         1.7699 (1.0)        1.9427 (1.0)        1.8348 (1.0)       0.0613 (1.0)        1.8271 (1.0)       0.1039 (1.0)           4;0  545.0284 (1.0)          10           1
test_incremental_edit[django-ty]            3.3015 (1.87)       3.7816 (1.95)       3.5165 (1.92)      0.1275 (2.08)       3.5194 (1.93)      0.1163 (1.12)          2;1  284.3764 (0.52)         10           1
test_incremental_edit[django-pyrefly]      21.2110 (11.98)     29.9794 (15.43)     25.4880 (13.89)     3.1539 (51.45)     26.3823 (14.44)     5.5899 (53.81)         4;0   39.2342 (0.07)         10           1
test_incremental_edit[django-pyright]     330.7418 (186.87)   381.0605 (196.15)   354.0818 (192.98)   21.3677 (348.54)   341.3754 (186.84)   39.9063 (384.17)        5;0    2.8242 (0.01)         10           1
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'sympy': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[sympy-ty]            3.3006 (1.0)        4.1840 (1.0)        3.5511 (1.0)      0.2782 (1.0)        3.4514 (1.0)       0.3839 (1.0)           1;0  281.6062 (1.0)          10           1
test_incremental_edit[sympy-pyrefly]      28.2025 (8.54)      38.2077 (9.13)      33.0703 (9.31)     3.0461 (10.95)     32.1000 (9.30)      4.1055 (10.69)         3;0   30.2386 (0.11)         10           1
test_incremental_edit[sympy-zuban]        62.8081 (19.03)     67.0972 (16.04)     63.7676 (17.96)    1.3140 (4.72)      63.3715 (18.36)     0.7175 (1.87)          1;2   15.6819 (0.06)         10           1
test_incremental_edit[sympy-pyright]     465.8610 (141.14)   487.8697 (116.60)   479.7846 (135.11)   7.3209 (26.31)    478.8293 (138.73)   10.6199 (27.66)         3;0    2.0843 (0.01)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'openai': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[openai-zuban]         3.4460 (1.0)        3.6128 (1.0)        3.5186 (1.0)      0.0547 (1.0)        3.5069 (1.0)      0.0987 (1.0)           4;0  284.2066 (1.0)          10           1
test_incremental_edit[openai-ty]            4.0372 (1.17)       4.6081 (1.28)       4.2205 (1.20)     0.1608 (2.94)       4.1701 (1.19)     0.1545 (1.57)          2;1  236.9413 (0.83)         10           1
test_incremental_edit[openai-pyrefly]      70.9413 (20.59)     87.7718 (24.30)     82.7103 (23.51)    5.0859 (93.06)     83.1189 (23.70)    5.0480 (51.16)         1;1   12.0904 (0.04)         10           1
test_incremental_edit[openai-pyright]     457.0089 (132.62)   489.3018 (135.44)   478.7871 (136.07)   8.6623 (158.50)   481.2125 (137.22)   7.4462 (75.47)         2;1    2.0886 (0.01)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pytest': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[pytest-ty]            6.8428 (1.0)        8.1702 (1.0)        7.1629 (1.0)      0.3906 (2.22)       7.0255 (1.0)      0.2071 (1.03)          1;1  139.6083 (1.0)          10           1
test_incremental_edit[pytest-zuban]        26.0735 (3.81)      26.7175 (3.27)      26.3351 (3.68)     0.1758 (1.0)       26.3459 (3.75)     0.2007 (1.0)           2;1   37.9721 (0.27)         10           1
test_incremental_edit[pytest-pyrefly]      55.3168 (8.08)      62.2285 (7.62)      58.5314 (8.17)     2.2135 (12.59)     58.4364 (8.32)     2.6986 (13.45)         3;0   17.0848 (0.12)         10           1
test_incremental_edit[pytest-pyright]     458.6860 (67.03)    490.4299 (60.03)    481.3327 (67.20)    8.7184 (49.58)    483.3412 (68.80)    6.7729 (33.74)         2;1    2.0776 (0.01)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```

### Fetch diagnostics

```shell
----------------------------------------------------------------------------------------- benchmark 'black': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[black-ty]           49.7725 (1.0)       53.6120 (1.0)       50.8020 (1.0)      1.1426 (2.78)      50.2677 (1.0)      1.0933 (1.74)          1;1  19.6843 (1.0)          10           1
test_fetch_diagnostics[black-zuban]        68.9572 (1.39)      73.7763 (1.38)      71.2262 (1.40)     1.4690 (3.57)      71.0236 (1.41)     2.1367 (3.40)          2;0  14.0398 (0.71)         10           1
test_fetch_diagnostics[black-pyrefly]     179.8352 (3.61)     181.0037 (3.38)     180.5095 (3.55)     0.4111 (1.0)      180.5079 (3.59)     0.6513 (1.03)          4;0   5.5399 (0.28)         10           1
test_fetch_diagnostics[black-pyright]     299.9607 (6.03)     302.2230 (5.64)     300.9091 (5.92)     0.6684 (1.63)     300.8832 (5.99)     0.6293 (1.0)           3;0   3.3233 (0.17)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'discord.py': 4 tests ------------------------------------------------------------------------------------------
Name (time in ms)                                   Min                 Max                Mean             StdDev              Median                IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[discord.py-ty]           68.9368 (1.0)       71.0936 (1.0)       69.7636 (1.0)       0.6222 (2.47)      69.6162 (1.0)       0.8166 (4.21)          2;0  14.3341 (1.0)          10           1
test_fetch_diagnostics[discord.py-zuban]       177.4120 (2.57)     184.2058 (2.59)     180.0302 (2.58)      2.0807 (8.26)     179.8533 (2.58)      1.9461 (10.03)         3;1   5.5546 (0.39)         10           1
test_fetch_diagnostics[discord.py-pyrefly]     187.9900 (2.73)     188.8244 (2.66)     188.3708 (2.70)      0.2520 (1.0)      188.3499 (2.71)      0.1941 (1.0)           4;2   5.3087 (0.37)         10           1
test_fetch_diagnostics[discord.py-pyright]     621.1201 (9.01)     663.5259 (9.33)     630.2578 (9.03)     12.6775 (50.30)    626.5515 (9.00)     11.5769 (59.64)         1;1   1.5867 (0.11)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------- benchmark 'homeassistant': 4 tests ---------------------------------------------------------------------------------------------
Name (time in ms)                                        Min                   Max                  Mean             StdDev                Median                IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[homeassistant-ty]             76.4777 (1.0)         79.5436 (1.0)         77.5563 (1.0)       1.0143 (1.0)         77.3730 (1.0)       1.1542 (1.12)          3;0  12.8939 (1.0)          10           1
test_fetch_diagnostics[homeassistant-zuban]         214.2382 (2.80)       219.2897 (2.76)       217.0925 (2.80)      1.7237 (1.70)       217.0206 (2.80)      2.0827 (2.02)          4;0   4.6063 (0.36)         10           1
test_fetch_diagnostics[homeassistant-pyrefly]       236.2060 (3.09)       239.4906 (3.01)       237.6687 (3.06)      1.0456 (1.03)       237.4407 (3.07)      1.0302 (1.0)           3;0   4.2075 (0.33)         10           1
test_fetch_diagnostics[homeassistant-pyright]     1,890.3885 (24.72)    1,924.0052 (24.19)    1,905.1369 (24.56)    10.7615 (10.61)    1,903.1950 (24.60)    14.3797 (13.96)         4;0   0.5249 (0.04)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'isort': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median                IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[isort-ty]           38.2180 (1.0)       39.0173 (1.0)       38.6539 (1.0)      0.3043 (1.0)       38.5778 (1.0)       0.6178 (1.0)           4;0  25.8706 (1.0)          10           1
test_fetch_diagnostics[isort-zuban]        39.6183 (1.04)      44.7363 (1.15)      41.2833 (1.07)     1.4294 (4.70)      40.9556 (1.06)      1.3667 (2.21)          2;1  24.2229 (0.94)         10           1
test_fetch_diagnostics[isort-pyrefly]     126.7168 (3.32)     140.7936 (3.61)     134.1324 (3.47)     5.9800 (19.65)    134.6929 (3.49)     11.4701 (18.57)         4;0   7.4553 (0.29)         10           1
test_fetch_diagnostics[isort-pyright]     355.6153 (9.30)     360.0408 (9.23)     358.0638 (9.26)     1.4327 (4.71)     358.1251 (9.28)      2.5620 (4.15)          4;0   2.7928 (0.11)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'jinja': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[jinja-ty]           32.9362 (1.0)       33.8312 (1.0)       33.3603 (1.0)      0.2775 (1.0)       33.3035 (1.0)      0.2491 (1.0)           3;1  29.9758 (1.0)          10           1
test_fetch_diagnostics[jinja-zuban]        85.7727 (2.60)      88.3310 (2.61)      86.9519 (2.61)     0.7278 (2.62)      87.0239 (2.61)     0.7648 (3.07)          2;0  11.5006 (0.38)         10           1
test_fetch_diagnostics[jinja-pyrefly]     125.6743 (3.82)     126.7780 (3.75)     126.3703 (3.79)     0.3741 (1.35)     126.4106 (3.80)     0.6636 (2.66)          4;0   7.9133 (0.26)         10           1
test_fetch_diagnostics[jinja-pyright]     353.2582 (10.73)    361.2105 (10.68)    356.3589 (10.68)    2.3240 (8.38)     355.8286 (10.68)    3.4593 (13.89)         2;0   2.8062 (0.09)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pandas': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers     OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[pandas-ty]          279.2997 (1.0)      287.5801 (1.0)      282.1658 (1.0)      2.8001 (1.0)      281.3782 (1.0)      4.2798 (1.74)          3;0  3.5440 (1.0)          10           1
test_fetch_diagnostics[pandas-pyrefly]     539.1561 (1.93)     562.5021 (1.96)     543.9112 (1.93)     6.9893 (2.50)     541.4131 (1.92)     2.4565 (1.0)           1;2  1.8385 (0.52)         10           1
test_fetch_diagnostics[pandas-pyright]     629.9906 (2.26)     647.6225 (2.25)     639.1170 (2.27)     5.6742 (2.03)     640.4880 (2.28)     9.5839 (3.90)          4;0  1.5647 (0.44)         10           1
test_fetch_diagnostics[pandas-zuban]       666.4379 (2.39)     680.6972 (2.37)     673.7827 (2.39)     4.4995 (1.61)     673.4846 (2.39)     6.0168 (2.45)          3;0  1.4842 (0.42)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

--------------------------------------------------------------------------------------------- benchmark 'prefect': 4 tests ---------------------------------------------------------------------------------------------
Name (time in ms)                                  Min                   Max                  Mean             StdDev                Median                IQR            Outliers     OPS            Rounds  Iterations
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[prefect-ty]            126.2773 (1.0)        127.4442 (1.0)        126.7459 (1.0)       0.3508 (1.0)        126.8246 (1.0)       0.5181 (1.0)           3;0  7.8898 (1.0)          10           1
test_fetch_diagnostics[prefect-pyrefly]       332.9010 (2.64)       467.9147 (3.67)       452.5213 (3.57)     42.0522 (119.87)     465.0061 (3.67)      2.8783 (5.56)          1;1  2.2098 (0.28)         10           1
test_fetch_diagnostics[prefect-zuban]         859.7134 (6.81)       865.6050 (6.79)       863.4421 (6.81)      2.2602 (6.44)       864.5682 (6.82)      3.9808 (7.68)          3;0  1.1582 (0.15)         10           1
test_fetch_diagnostics[prefect-pyright]     1,102.1569 (8.73)     1,130.7971 (8.87)     1,113.3106 (8.78)     10.0063 (28.52)    1,112.3842 (8.77)     16.5983 (32.04)         5;0  0.8982 (0.11)         10           1
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------- benchmark 'pytorch': 4 tests ---------------------------------------------------------------------------------------------
Name (time in ms)                                  Min                   Max                  Mean             StdDev                Median                IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[pytorch-ty]             54.2860 (1.0)         55.4414 (1.0)         54.6924 (1.0)       0.3505 (1.0)         54.6453 (1.0)       0.4649 (1.0)           2;0  18.2841 (1.0)          10           1
test_fetch_diagnostics[pytorch-pyrefly]       116.7863 (2.15)       145.4521 (2.62)       128.6864 (2.35)     14.0053 (39.96)      118.9156 (2.18)     27.4318 (59.00)         4;0   7.7708 (0.43)         10           1
test_fetch_diagnostics[pytorch-pyright]       702.6213 (12.94)      709.5476 (12.80)      705.4807 (12.90)     2.5295 (7.22)       704.5238 (12.89)     4.3440 (9.34)          3;0   1.4175 (0.08)         10           1
test_fetch_diagnostics[pytorch-zuban]       1,825.0715 (33.62)    1,860.6000 (33.56)    1,835.6793 (33.56)     9.9072 (28.27)    1,835.3201 (33.59)     8.8780 (19.10)         2;1   0.5448 (0.03)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'httpx': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[httpx-ty]           35.2834 (1.0)       35.4907 (1.0)       35.4264 (1.0)      0.0626 (1.0)       35.4466 (1.0)      0.0485 (1.0)           3;1  28.2275 (1.0)          10           1
test_fetch_diagnostics[httpx-zuban]        69.2425 (1.96)      71.2874 (2.01)      70.2522 (1.98)     0.6870 (10.98)     70.2971 (1.98)     0.9758 (20.12)         3;0  14.2344 (0.50)         10           1
test_fetch_diagnostics[httpx-pyrefly]     114.3010 (3.24)     118.0325 (3.33)     115.3196 (3.26)     1.1948 (19.09)    114.8530 (3.24)     1.1663 (24.05)         2;1   8.6716 (0.31)         10           1
test_fetch_diagnostics[httpx-pyright]     224.9341 (6.38)     228.4704 (6.44)     226.4147 (6.39)     1.0548 (16.86)    226.3045 (6.38)     1.0174 (20.98)         3;1   4.4167 (0.16)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------------ benchmark 'numpy': 4 tests -----------------------------------------------------------------------------------------------
Name (time in ms)                                 Min                    Max                   Mean             StdDev                 Median                 IQR            Outliers     OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[numpy-ty]             131.2776 (1.0)         135.9070 (1.0)         133.3796 (1.0)       1.7791 (1.24)        133.3071 (1.0)        3.2879 (3.54)          3;0  7.4974 (1.0)          10           1
test_fetch_diagnostics[numpy-pyrefly]        562.9346 (4.29)        568.0607 (4.18)        564.3641 (4.23)      1.4365 (1.0)         564.1055 (4.23)       0.9281 (1.0)           1;1  1.7719 (0.24)         10           1
test_fetch_diagnostics[numpy-pyright]      1,182.4547 (9.01)      1,212.2849 (8.92)      1,199.6223 (8.99)      9.0291 (6.29)      1,198.6239 (8.99)      12.4973 (13.47)         3;0  0.8336 (0.11)         10           1
test_fetch_diagnostics[numpy-zuban]       36,078.9349 (274.83)   36,423.6785 (268.00)   36,193.5729 (271.36)   98.8916 (68.84)    36,198.7695 (271.54)   119.7505 (129.02)        2;1  0.0276 (0.00)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'fastapi': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                                Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[fastapi-ty]           77.1735 (1.0)       80.8112 (1.0)       78.1685 (1.0)      1.0066 (1.72)      78.0631 (1.0)      0.6446 (1.06)          1;1  12.7929 (1.0)          10           1
test_fetch_diagnostics[fastapi-zuban]       171.4969 (2.22)     177.0828 (2.19)     173.4509 (2.22)     1.8097 (3.10)     173.0481 (2.22)     2.5310 (4.14)          3;0   5.7653 (0.45)         10           1
test_fetch_diagnostics[fastapi-pyrefly]     199.6927 (2.59)     201.7180 (2.50)     200.3882 (2.56)     0.5838 (1.0)      200.3402 (2.57)     0.6110 (1.0)           2;1   4.9903 (0.39)         10           1
test_fetch_diagnostics[fastapi-pyright]     457.2369 (5.92)     470.3823 (5.82)     465.9305 (5.96)     3.9981 (6.85)     466.0065 (5.97)     4.5289 (7.41)          3;1   2.1462 (0.17)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'sqlalchemy': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                                   Min                 Max                Mean            StdDev              Median               IQR            Outliers     OPS            Rounds  Iterations
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[sqlalchemy-ty]          152.1410 (1.0)      156.5023 (1.0)      153.5642 (1.0)      1.2746 (1.0)      153.1719 (1.0)      1.3159 (1.0)           2;1  6.5119 (1.0)          10           1
test_fetch_diagnostics[sqlalchemy-pyrefly]     250.0255 (1.64)     256.0001 (1.64)     251.9413 (1.64)     1.6665 (1.31)     251.7372 (1.64)     1.6916 (1.29)          2;1  3.9692 (0.61)         10           1
test_fetch_diagnostics[sqlalchemy-pyright]     270.1789 (1.78)     276.0185 (1.76)     272.7359 (1.78)     1.6008 (1.26)     272.7561 (1.78)     1.5684 (1.19)          2;1  3.6666 (0.56)         10           1
test_fetch_diagnostics[sqlalchemy-zuban]       383.2057 (2.52)     399.6241 (2.55)     386.9370 (2.52)     4.6166 (3.62)     385.5155 (2.52)     2.3762 (1.81)          1;1  2.5844 (0.40)         10           1
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'rich': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[rich-ty]           32.5466 (1.0)       35.0840 (1.0)       33.4349 (1.0)      0.8179 (1.02)      33.1656 (1.0)      0.7745 (1.45)          4;1  29.9089 (1.0)          10           1
test_fetch_diagnostics[rich-zuban]        79.5685 (2.44)      82.3503 (2.35)      80.7725 (2.42)     0.8009 (1.0)       80.6681 (2.43)     0.5338 (1.0)           3;2  12.3804 (0.41)         10           1
test_fetch_diagnostics[rich-pyrefly]      99.5237 (3.06)     115.1077 (3.28)     110.9954 (3.32)     5.6315 (7.03)     113.2185 (3.41)     1.7742 (3.32)          2;2   9.0094 (0.30)         10           1
test_fetch_diagnostics[rich-pyright]     309.8927 (9.52)     314.1458 (8.95)     311.3170 (9.31)     1.3331 (1.66)     310.9984 (9.38)     1.9001 (3.56)          3;0   3.2122 (0.11)         10           1
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'django': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[django-ty]           20.0283 (1.0)       20.3741 (1.0)       20.2544 (1.0)      0.1078 (1.0)       20.2993 (1.0)      0.1558 (1.0)           2;0  49.3719 (1.0)          10           1
test_fetch_diagnostics[django-zuban]        45.0162 (2.25)      47.3812 (2.33)      46.3298 (2.29)     0.7499 (6.96)      46.4050 (2.29)     0.7135 (4.58)          4;1  21.5844 (0.44)         10           1
test_fetch_diagnostics[django-pyrefly]      90.8160 (4.53)      96.1161 (4.72)      94.1640 (4.65)     2.2035 (20.44)     95.3465 (4.70)     4.3802 (28.11)         3;0  10.6198 (0.22)         10           1
test_fetch_diagnostics[django-pyright]     587.8771 (29.35)    610.7550 (29.98)    593.6576 (29.31)    8.6595 (80.33)    589.8123 (29.06)    2.7981 (17.96)         2;2   1.6845 (0.03)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'sympy': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[sympy-ty]           58.6616 (1.0)       59.7642 (1.0)       58.9308 (1.0)      0.3456 (1.0)       58.8147 (1.0)      0.2125 (1.0)           2;2  16.9690 (1.0)          10           1
test_fetch_diagnostics[sympy-pyrefly]     179.4386 (3.06)     183.1834 (3.07)     180.5083 (3.06)     1.0781 (3.12)     180.2387 (3.06)     0.5938 (2.79)          1;1   5.5399 (0.33)         10           1
test_fetch_diagnostics[sympy-zuban]       260.1722 (4.44)     274.6859 (4.60)     265.9684 (4.51)     4.4955 (13.01)    264.4641 (4.50)     7.1645 (33.72)         2;0   3.7598 (0.22)         10           1
test_fetch_diagnostics[sympy-pyright]     392.3544 (6.69)     400.7913 (6.71)     396.7093 (6.73)     2.7972 (8.09)     396.7134 (6.75)     5.3469 (25.16)         4;0   2.5207 (0.15)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'openai': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[openai-ty]           53.9095 (1.0)       55.5418 (1.0)       54.4562 (1.0)      0.5090 (1.0)       54.2648 (1.0)      0.6371 (1.0)           2;0  18.3634 (1.0)          10           1
test_fetch_diagnostics[openai-zuban]       139.0193 (2.58)     143.9898 (2.59)     141.1401 (2.59)     1.4470 (2.84)     140.7476 (2.59)     1.9043 (2.99)          2;0   7.0852 (0.39)         10           1
test_fetch_diagnostics[openai-pyrefly]     188.4392 (3.50)     202.4323 (3.64)     199.4188 (3.66)     5.1057 (10.03)    201.7685 (3.72)     1.2412 (1.95)          2;2   5.0146 (0.27)         10           1
test_fetch_diagnostics[openai-pyright]     513.3347 (9.52)     518.7722 (9.34)     515.7981 (9.47)     2.2311 (4.38)     515.5012 (9.50)     4.6511 (7.30)          5;0   1.9387 (0.11)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pytest': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[pytest-ty]           58.8774 (1.0)       60.7671 (1.0)       60.0104 (1.0)      0.7348 (1.0)       60.3098 (1.0)      1.2683 (1.04)          4;0  16.6638 (1.0)          10           1
test_fetch_diagnostics[pytest-zuban]       132.7784 (2.26)     135.7364 (2.23)     134.2270 (2.24)     1.0887 (1.48)     134.4337 (2.23)     1.9573 (1.60)          5;0   7.4501 (0.45)         10           1
test_fetch_diagnostics[pytest-pyrefly]     183.1395 (3.11)     186.5047 (3.07)     185.1065 (3.08)     1.0400 (1.42)     185.1994 (3.07)     1.2209 (1.0)           4;0   5.4023 (0.32)         10           1
test_fetch_diagnostics[pytest-pyright]     289.3343 (4.91)     291.7467 (4.80)     290.7208 (4.84)     0.7864 (1.07)     290.6446 (4.82)     1.2309 (1.01)          3;0   3.4397 (0.21)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```
