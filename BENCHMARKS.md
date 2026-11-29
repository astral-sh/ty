# Benchmarks

All benchmarks were computed on macOS (Apple M3 Max 16, 128 GB) with the following tool versions:

- [Pyrefly](https://pypi.org/project/pyrefly/) 1.4.0
- [Pyright](https://www.npmjs.com/package/pyright) 1.1.414
- [mypy](https://pypi.org/project/mypy/) 2.4.0
- [ty](https://pypi.org/project/ty/) 0.0.113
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
  Time (mean ± σ):      52.4 ms ±   2.5 ms    [User: 343.8 ms, System: 28.3 ms]
  Range (min … max):    47.7 ms …  59.3 ms    41 runs
  Memory (peak RSS):  127.0 MiB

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
    2.42 ± 0.12 times faster than Pyrefly
    2.74 ± 0.14 times faster than Zuban
   17.56 ± 0.86 times faster than mypy
   31.72 ± 1.55 times faster than Pyright

-------------------------------------------------------------------------------

discord.py
----------

Benchmark 1: ty
  Time (mean ± σ):     102.4 ms ±   6.5 ms    [User: 934.0 ms, System: 66.5 ms]
  Range (min … max):    92.9 ms … 125.3 ms    25 runs
  Memory (peak RSS):  205.8 MiB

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
    1.69 ± 0.12 times faster than Pyrefly
    3.48 ± 0.22 times faster than Zuban
   20.37 ± 1.30 times faster than mypy
   38.92 ± 2.48 times faster than Pyright

-------------------------------------------------------------------------------

homeassistant
-------------

Benchmark 1: ty
  Time (mean ± σ):      1.750 s ±  0.081 s    [User: 20.658 s, System: 4.116 s]
  Range (min … max):    1.692 s …  1.917 s    10 runs
  Memory (peak RSS):  3,333 MiB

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
    1.32 ± 0.06 times faster than Pyrefly
    4.26 ± 0.20 times faster than Zuban
   29.72 ± 1.41 times faster than mypy
   72.52 ± 5.32 times faster than Pyright

-------------------------------------------------------------------------------

isort
-----

Benchmark 1: ty
  Time (mean ± σ):      53.2 ms ±   1.3 ms    [User: 158.7 ms, System: 15.6 ms]
  Range (min … max):    51.0 ms …  57.5 ms    38 runs
  Memory (peak RSS):   82.1 MiB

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
    1.24 ± 0.04 times faster than Zuban
    1.98 ± 0.06 times faster than Pyrefly
    8.54 ± 0.22 times faster than mypy
   30.63 ± 0.80 times faster than Pyright

-------------------------------------------------------------------------------

jinja
-----

Benchmark 1: ty
  Time (mean ± σ):      40.4 ms ±   1.6 ms    [User: 198.1 ms, System: 17.1 ms]
  Range (min … max):    38.1 ms …  46.5 ms    46 runs
  Memory (peak RSS):   91.8 MiB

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
    2.09 ± 0.09 times faster than Zuban
    2.58 ± 0.11 times faster than Pyrefly
   13.60 ± 0.60 times faster than mypy
   29.19 ± 1.20 times faster than Pyright

-------------------------------------------------------------------------------

pandas
------

Benchmark 1: ty
  Time (mean ± σ):     318.5 ms ±  16.1 ms    [User: 3320.8 ms, System: 196.0 ms]
  Range (min … max):   299.8 ms … 346.6 ms    10 runs
  Memory (peak RSS):  567.4 MiB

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
    2.79 ± 0.17 times faster than Pyrefly
    4.43 ± 0.23 times faster than Zuban
   32.87 ± 1.67 times faster than mypy
   49.58 ± 2.53 times faster than Pyright

-------------------------------------------------------------------------------

pandas-stubs
------------

Benchmark 1: ty
  Time (mean ± σ):      60.8 ms ±   3.4 ms    [User: 287.1 ms, System: 39.9 ms]
  Range (min … max):    52.6 ms …  66.5 ms    35 runs
  Memory (peak RSS):  148.5 MiB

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
    3.23 ± 0.18 times faster than Pyrefly
    4.46 ± 0.25 times faster than Zuban
   35.71 ± 2.01 times faster than Pyright
   78.38 ± 4.45 times faster than mypy

-------------------------------------------------------------------------------

prefect
-------

Benchmark 1: ty
  Time (mean ± σ):      89.5 ms ±   6.5 ms    [User: 532.7 ms, System: 45.1 ms]
  Range (min … max):    81.3 ms … 114.8 ms    27 runs
  Memory (peak RSS):  217.7 MiB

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
    3.03 ± 0.25 times faster than Pyrefly
   10.59 ± 0.78 times faster than Zuban
   31.55 ± 2.32 times faster than Pyright
   80.35 ± 5.97 times faster than mypy

-------------------------------------------------------------------------------

pytorch
-------

Benchmark 1: ty
  Time (mean ± σ):     990.6 ms ±  24.8 ms    [User: 12233.8 ms, System: 968.5 ms]
  Range (min … max):   959.1 ms … 1026.4 ms    10 runs
  Memory (peak RSS):  1,524 MiB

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
    1.22 ± 0.03 times faster than Pyrefly
    3.50 ± 0.09 times faster than Zuban
   25.61 ± 0.64 times faster than mypy
   74.71 ± 2.41 times faster than Pyright

-------------------------------------------------------------------------------

httpx
-----

Benchmark 1: ty
  Time (mean ± σ):      51.2 ms ±   1.7 ms    [User: 165.5 ms, System: 17.7 ms]
  Range (min … max):    47.9 ms …  54.7 ms    39 runs
  Memory (peak RSS):   96.3 MiB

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
    2.05 ± 0.07 times faster than Zuban
    2.30 ± 0.09 times faster than Pyrefly
   17.61 ± 0.63 times faster than mypy
   18.55 ± 0.68 times faster than Pyright

-------------------------------------------------------------------------------

numpy
-----

Benchmark 1: ty
  Time (mean ± σ):     158.5 ms ±   8.6 ms    [User: 840.2 ms, System: 67.5 ms]
  Range (min … max):   146.1 ms … 171.9 ms    15 runs
  Memory (peak RSS):  253.6 MiB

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
     3.67 ±  0.27 times faster than Pyrefly
   133.90 ±  7.31 times faster than Pyright
   510.70 ± 28.07 times faster than mypy

-------------------------------------------------------------------------------

fastapi
-------

Benchmark 1: ty
  Time (mean ± σ):      63.8 ms ±   2.8 ms    [User: 287.7 ms, System: 28.4 ms]
  Range (min … max):    59.8 ms …  70.7 ms    35 runs
  Memory (peak RSS):  135.9 MiB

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
    2.99 ± 0.14 times faster than Zuban
    4.66 ± 0.21 times faster than Pyrefly
   30.60 ± 1.36 times faster than mypy
   34.72 ± 1.53 times faster than Pyright

-------------------------------------------------------------------------------

sqlalchemy
----------

Benchmark 1: ty
  Time (mean ± σ):     221.8 ms ±   9.1 ms    [User: 2506.7 ms, System: 131.1 ms]
  Range (min … max):   206.9 ms … 239.5 ms    12 runs
  Memory (peak RSS):  376.0 MiB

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
    1.37 ± 0.07 times faster than Pyrefly
    2.98 ± 0.12 times faster than Zuban
   17.73 ± 0.74 times faster than mypy
   44.19 ± 1.85 times faster than Pyright

-------------------------------------------------------------------------------

rich
----

Benchmark 1: ty
  Time (mean ± σ):      52.1 ms ±   5.1 ms    [User: 300.5 ms, System: 28.4 ms]
  Range (min … max):    43.9 ms …  71.3 ms    41 runs
  Memory (peak RSS):  116.4 MiB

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
    2.36 ± 0.24 times faster than Pyrefly
    2.50 ± 0.25 times faster than Zuban
   23.20 ± 2.29 times faster than mypy
   48.18 ± 4.73 times faster than Pyright

-------------------------------------------------------------------------------

django
------

Benchmark 1: ty
  Time (mean ± σ):     203.8 ms ±  27.2 ms    [User: 1788.9 ms, System: 680.6 ms]
  Range (min … max):   181.0 ms … 268.5 ms    13 runs
  Memory (peak RSS):  295.2 MiB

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
    1.27 ± 0.17 times faster than Pyrefly
    2.51 ± 0.34 times faster than Zuban
   12.00 ± 1.60 times faster than mypy
   34.01 ± 4.54 times faster than Pyright

-------------------------------------------------------------------------------

sympy
-----

Benchmark 1: ty
  Time (mean ± σ):     460.3 ms ±  22.6 ms    [User: 5575.5 ms, System: 491.1 ms]
  Range (min … max):   434.1 ms … 512.8 ms    10 runs
  Memory (peak RSS):  678.1 MiB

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
    1.14 ± 0.06 times faster than Pyrefly
    2.67 ± 0.13 times faster than Zuban
   14.44 ± 0.71 times faster than mypy
   65.28 ± 3.23 times faster than Pyright

-------------------------------------------------------------------------------

openai
------

Benchmark 1: ty
  Time (mean ± σ):     206.8 ms ±  11.6 ms    [User: 1682.3 ms, System: 429.3 ms]
  Range (min … max):   185.7 ms … 222.0 ms    12 runs
  Memory (peak RSS):  307.9 MiB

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
    2.24 ± 0.14 times faster than Pyrefly
    4.16 ± 0.24 times faster than Zuban
   32.74 ± 1.85 times faster than mypy
   39.51 ± 2.24 times faster than Pyright

-------------------------------------------------------------------------------

pytest
------

Benchmark 1: ty
  Time (mean ± σ):     126.4 ms ±  12.4 ms    [User: 1002.3 ms, System: 77.2 ms]
  Range (min … max):   108.2 ms … 148.3 ms    19 runs
  Memory (peak RSS):  238.2 MiB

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
    1.80 ± 0.25 times faster than Pyrefly
    4.67 ± 0.46 times faster than Zuban
   18.83 ± 1.86 times faster than mypy
   36.18 ± 3.56 times faster than Pyright
```

## LSP

### Incremental edit

Zuban's server crashed on the incremental edits in discord.py, NumPy, and PyTorch.

```shell
---------------------------------------------------------------------------------------- benchmark 'black': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[black-ty]           12.0893 (1.0)       13.0547 (1.0)       12.6168 (1.0)      0.2682 (1.0)       12.6675 (1.0)      0.3203 (1.0)           2;0  79.2592 (1.0)          10           1
test_incremental_edit[black-zuban]        18.8832 (1.56)      20.8855 (1.60)      19.3794 (1.54)     0.6267 (2.34)      19.2328 (1.52)     0.5062 (1.58)          2;1  51.6012 (0.65)         10           1
test_incremental_edit[black-pyrefly]      86.7763 (7.18)      97.2985 (7.45)      91.4009 (7.24)     3.0032 (11.20)     91.2891 (7.21)     4.0361 (12.60)         2;0  10.9408 (0.14)         10           1
test_incremental_edit[black-pyright]     540.2310 (44.69)    562.2411 (43.07)    549.4405 (43.55)    6.7233 (25.07)    548.0737 (43.27)    8.5098 (26.57)         4;0   1.8200 (0.02)         10           1
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'discord.py': 3 tests -----------------------------------------------------------------------------------------
Name (time in ms)                                  Min                 Max                Mean             StdDev              Median                IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[discord.py-ty]           17.9608 (1.0)       19.9703 (1.0)       18.5532 (1.0)       0.5830 (1.0)       18.3827 (1.0)       0.4836 (1.0)           2;1  53.8992 (1.0)          10           1
test_incremental_edit[discord.py-pyrefly]      72.6280 (4.04)      82.8766 (4.15)      76.5269 (4.12)      3.7789 (6.48)      74.9435 (4.08)      7.2071 (14.90)         4;0  13.0673 (0.24)         10           1
test_incremental_edit[discord.py-pyright]     488.6511 (27.21)    541.3492 (27.11)    517.2384 (27.88)    16.5382 (28.37)    512.2913 (27.87)    22.0510 (45.60)         3;0   1.9333 (0.04)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'homeassistant': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                                     Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[homeassistant-ty]           20.2725 (1.0)       22.3687 (1.0)       21.2564 (1.0)      0.7439 (2.07)      21.1723 (1.0)      1.3946 (3.55)          4;0  47.0447 (1.0)          10           1
test_incremental_edit[homeassistant-pyrefly]      55.8462 (2.75)      85.5288 (3.82)      75.6855 (3.56)     8.0570 (22.42)     76.3312 (3.61)     4.9400 (12.58)         3;1  13.2126 (0.28)         10           1
test_incremental_edit[homeassistant-zuban]        56.2561 (2.77)      57.5430 (2.57)      57.0332 (2.68)     0.3593 (1.0)       57.0851 (2.70)     0.3927 (1.0)           2;0  17.5336 (0.37)         10           1
test_incremental_edit[homeassistant-pyright]     564.8898 (27.86)    580.5012 (25.95)    574.4756 (27.03)    4.9935 (13.90)    573.7045 (27.10)    6.9113 (17.60)         3;0   1.7407 (0.04)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'isort': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[isort-zuban]         5.6747 (1.0)        5.9072 (1.0)        5.7474 (1.0)      0.0701 (1.0)        5.7302 (1.0)      0.0773 (1.0)           2;1  173.9902 (1.0)          10           1
test_incremental_edit[isort-ty]           14.7975 (2.61)      15.7741 (2.67)      15.1264 (2.63)     0.3018 (4.31)      14.9987 (2.62)     0.4474 (5.78)          2;0   66.1097 (0.38)         10           1
test_incremental_edit[isort-pyrefly]      42.7818 (7.54)      57.5799 (9.75)      52.8906 (9.20)     4.5220 (64.55)     54.9351 (9.59)     5.5654 (71.97)         2;0   18.9070 (0.11)         10           1
test_incremental_edit[isort-pyright]     419.7210 (73.96)    429.1457 (72.65)    425.1017 (73.96)    2.9371 (41.93)    424.9466 (74.16)    4.3485 (56.23)         3;0    2.3524 (0.01)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------ benchmark 'jinja': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean             StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[jinja-ty]            8.2484 (1.0)       10.5583 (1.0)        8.7525 (1.0)       0.6755 (5.04)       8.5769 (1.0)       0.4271 (2.37)          1;1  114.2529 (1.0)          10           1
test_incremental_edit[jinja-zuban]        19.9754 (2.42)      20.4125 (1.93)      20.1366 (2.30)      0.1340 (1.0)       20.1239 (2.35)      0.1803 (1.0)           3;0   49.6609 (0.43)         10           1
test_incremental_edit[jinja-pyrefly]      53.2751 (6.46)      67.2008 (6.36)      60.3027 (6.89)      4.5815 (34.19)     59.1167 (6.89)      5.8406 (32.40)         4;0   16.5830 (0.15)         10           1
test_incremental_edit[jinja-pyright]     476.3300 (57.75)    530.7210 (50.27)    503.8855 (57.57)    14.1706 (105.75)   505.3668 (58.92)    11.4062 (63.28)         2;2    1.9846 (0.02)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pandas': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean             StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[pandas-ty]           34.4188 (1.0)       36.2224 (1.0)       35.0913 (1.0)       0.6817 (1.0)       34.9858 (1.0)      1.1075 (1.0)           2;0  28.4971 (1.0)          10           1
test_incremental_edit[pandas-pyrefly]     243.4753 (7.07)     256.9783 (7.09)     248.6074 (7.08)      4.2473 (6.23)     247.6178 (7.08)     6.6526 (6.01)          2;0   4.0224 (0.14)         10           1
test_incremental_edit[pandas-zuban]       251.8713 (7.32)     259.0576 (7.15)     254.0977 (7.24)      2.2326 (3.27)     253.3567 (7.24)     2.0706 (1.87)          2;1   3.9355 (0.14)         10           1
test_incremental_edit[pandas-pyright]     662.6549 (19.25)    701.7632 (19.37)    691.2085 (19.70)    11.6618 (17.11)    695.5558 (19.88)    8.8209 (7.96)          1;1   1.4467 (0.05)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------ benchmark 'prefect': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean             StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[prefect-ty]            6.9407 (1.0)        8.5786 (1.0)        7.3720 (1.0)       0.4638 (1.15)       7.2848 (1.0)       0.3478 (1.0)           1;1  135.6493 (1.0)          10           1
test_incremental_edit[prefect-pyrefly]      51.3062 (7.39)      61.9334 (7.22)      56.2614 (7.63)      3.5354 (8.77)      57.8409 (7.94)      5.8660 (16.86)         4;0   17.7742 (0.13)         10           1
test_incremental_edit[prefect-zuban]       131.5461 (18.95)    132.8311 (15.48)    132.0289 (17.91)     0.4032 (1.0)      131.9307 (18.11)     0.4938 (1.42)          3;0    7.5741 (0.06)         10           1
test_incremental_edit[prefect-pyright]     660.4608 (95.16)    695.6145 (81.09)    680.8583 (92.36)    10.4803 (25.99)    682.6589 (93.71)    14.5401 (41.80)         3;0    1.4687 (0.01)         10           1
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'pytorch': 3 tests ----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[pytorch-ty]            3.2625 (1.0)        3.7001 (1.0)        3.4752 (1.0)      0.1248 (1.0)        3.4994 (1.0)      0.1036 (1.0)           3;2  287.7505 (1.0)          10           1
test_incremental_edit[pytorch-pyrefly]      20.1780 (6.18)      25.2127 (6.81)      22.7988 (6.56)     1.8837 (15.09)     23.4518 (6.70)     3.4646 (33.45)         4;0   43.8619 (0.15)         10           1
test_incremental_edit[pytorch-pyright]     411.6034 (126.16)   420.5795 (113.67)   416.2569 (119.78)   2.2362 (17.91)    416.0866 (118.90)   1.0938 (10.56)         2;2    2.4024 (0.01)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------ benchmark 'httpx': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean             StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[httpx-ty]            5.3182 (1.0)        5.8428 (1.0)        5.5455 (1.0)       0.1600 (1.0)        5.5390 (1.0)       0.2039 (1.09)          3;0  180.3272 (1.0)          10           1
test_incremental_edit[httpx-zuban]         9.5517 (1.80)      11.7660 (2.01)       9.9430 (1.79)      0.6486 (4.05)       9.7386 (1.76)      0.1877 (1.0)           1;1  100.5729 (0.56)         10           1
test_incremental_edit[httpx-pyrefly]      47.6866 (8.97)      57.0288 (9.76)      51.7039 (9.32)      2.8466 (17.79)     52.0920 (9.40)      3.3798 (18.01)         3;0   19.3409 (0.11)         10           1
test_incremental_edit[httpx-pyright]     414.3220 (77.91)    441.5353 (75.57)    426.5495 (76.92)    10.4990 (65.61)    426.0099 (76.91)    20.2930 (108.11)        5;0    2.3444 (0.01)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

--------------------------------------------------------------------------------------------- benchmark 'numpy': 3 tests --------------------------------------------------------------------------------------------
Name (time in ms)                               Min                   Max                  Mean             StdDev                Median               IQR            Outliers      OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[numpy-ty]             16.8387 (1.0)         18.8692 (1.0)         17.2609 (1.0)       0.5963 (1.0)         17.1125 (1.0)      0.4065 (1.0)           1;1  57.9344 (1.0)          10           1
test_incremental_edit[numpy-pyrefly]       330.8268 (19.65)      350.2634 (18.56)      343.7851 (19.92)     6.4024 (10.74)      346.1157 (20.23)    7.2750 (17.90)         3;0   2.9088 (0.05)         10           1
test_incremental_edit[numpy-pyright]     1,171.7334 (69.59)    1,205.3624 (63.88)    1,188.2385 (68.84)    10.2539 (17.20)    1,189.4224 (69.51)    9.2393 (22.73)         3;0   0.8416 (0.01)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'fastapi': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[fastapi-ty]            6.2970 (1.0)        6.9287 (1.0)        6.5646 (1.0)      0.2120 (1.65)       6.6085 (1.0)      0.3612 (2.02)          4;0  152.3320 (1.0)          10           1
test_incremental_edit[fastapi-zuban]         8.3563 (1.33)       8.7793 (1.27)       8.5171 (1.30)     0.1283 (1.0)        8.4884 (1.28)     0.1784 (1.0)           2;0  117.4108 (0.77)         10           1
test_incremental_edit[fastapi-pyrefly]      58.2667 (9.25)      69.4830 (10.03)     65.8294 (10.03)    3.4123 (26.60)     67.0105 (10.14)    4.0596 (22.76)         2;0   15.1908 (0.10)         10           1
test_incremental_edit[fastapi-pyright]     604.3037 (95.97)    621.4753 (89.70)    614.2073 (93.56)    5.5771 (43.48)    614.2024 (92.94)    8.3417 (46.76)         3;0    1.6281 (0.01)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'sqlalchemy': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                                  Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[sqlalchemy-ty]           10.0517 (1.0)       10.4658 (1.0)       10.1836 (1.0)      0.1452 (1.0)       10.0930 (1.0)      0.2256 (1.0)           1;0  98.1974 (1.0)          10           1
test_incremental_edit[sqlalchemy-pyrefly]      56.7484 (5.65)      84.5526 (8.08)      76.4313 (7.51)     7.9762 (54.92)     76.2125 (7.55)     7.9097 (35.06)         2;1  13.0836 (0.13)         10           1
test_incremental_edit[sqlalchemy-zuban]       198.5378 (19.75)    201.8470 (19.29)    199.5849 (19.60)    0.9838 (6.77)     199.1490 (19.73)    1.1792 (5.23)          2;0   5.0104 (0.05)         10           1
test_incremental_edit[sqlalchemy-pyright]     632.0858 (62.88)    647.3986 (61.86)    639.0595 (62.75)    5.6518 (38.92)    640.6409 (63.47)    9.4287 (41.79)         5;0   1.5648 (0.02)         10           1
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'rich': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                            Min                 Max                Mean            StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[rich-ty]            4.8883 (1.0)        6.1542 (1.0)        5.1437 (1.0)      0.3666 (1.0)        5.0846 (1.0)       0.1847 (1.0)           1;1  194.4126 (1.0)          10           1
test_incremental_edit[rich-zuban]        12.7459 (2.61)      14.8288 (2.41)      13.1219 (2.55)     0.6140 (1.68)      12.9070 (2.54)      0.2442 (1.32)          1;1   76.2082 (0.39)         10           1
test_incremental_edit[rich-pyrefly]      20.0278 (4.10)      41.4377 (6.73)      31.1428 (6.05)     7.2154 (19.68)     34.0170 (6.69)     12.2488 (66.33)         4;0   32.1102 (0.17)         10           1
test_incremental_edit[rich-pyright]     433.5527 (88.69)    446.9955 (72.63)    440.7714 (85.69)    4.4355 (12.10)    442.3849 (87.01)     6.2345 (33.76)         3;0    2.2687 (0.01)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'django': 4 tests ------------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean             StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[django-zuban]         1.7699 (1.0)        1.9427 (1.0)        1.8348 (1.0)       0.0613 (1.0)        1.8271 (1.0)       0.1039 (1.0)           4;0  545.0284 (1.0)          10           1
test_incremental_edit[django-ty]            3.2979 (1.86)       3.8511 (1.98)       3.5301 (1.92)      0.1439 (2.35)       3.5123 (1.92)      0.1356 (1.31)          2;1  283.2814 (0.52)         10           1
test_incremental_edit[django-pyrefly]      21.2110 (11.98)     29.9794 (15.43)     25.4880 (13.89)     3.1539 (51.45)     26.3823 (14.44)     5.5899 (53.81)         4;0   39.2342 (0.07)         10           1
test_incremental_edit[django-pyright]     330.7418 (186.87)   381.0605 (196.15)   354.0818 (192.98)   21.3677 (348.54)   341.3754 (186.84)   39.9063 (384.17)        5;0    2.8242 (0.01)         10           1
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'sympy': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[sympy-ty]            3.2437 (1.0)        3.6522 (1.0)        3.4879 (1.0)      0.1156 (1.0)        3.4806 (1.0)       0.1250 (1.0)           3;1  286.7065 (1.0)          10           1
test_incremental_edit[sympy-pyrefly]      28.2025 (8.69)      38.2077 (10.46)     33.0703 (9.48)     3.0461 (26.34)     32.1000 (9.22)      4.1055 (32.84)         3;0   30.2386 (0.11)         10           1
test_incremental_edit[sympy-zuban]        62.8081 (19.36)     67.0972 (18.37)     63.7676 (18.28)    1.3140 (11.36)     63.3715 (18.21)     0.7175 (5.74)          1;2   15.6819 (0.05)         10           1
test_incremental_edit[sympy-pyright]     465.8610 (143.62)   487.8697 (133.58)   479.7846 (137.56)   7.3209 (63.31)    478.8293 (137.57)   10.6199 (84.96)         3;0    2.0843 (0.01)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'openai': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[openai-zuban]         3.4460 (1.0)        3.6128 (1.0)        3.5186 (1.0)      0.0547 (1.0)        3.5069 (1.0)      0.0987 (1.0)           4;0  284.2066 (1.0)          10           1
test_incremental_edit[openai-ty]            3.9709 (1.15)       4.3697 (1.21)       4.2106 (1.20)     0.1253 (2.29)       4.2231 (1.20)     0.2054 (2.08)          3;0  237.4958 (0.84)         10           1
test_incremental_edit[openai-pyrefly]      70.9413 (20.59)     87.7718 (24.30)     82.7103 (23.51)    5.0859 (93.06)     83.1189 (23.70)    5.0480 (51.16)         1;1   12.0904 (0.04)         10           1
test_incremental_edit[openai-pyright]     457.0089 (132.62)   489.3018 (135.44)   478.7871 (136.07)   8.6623 (158.50)   481.2125 (137.22)   7.4462 (75.47)         2;1    2.0886 (0.01)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pytest': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[pytest-ty]            7.0737 (1.0)        7.7556 (1.0)        7.2698 (1.0)      0.1997 (1.14)       7.2234 (1.0)      0.1828 (1.0)           1;1  137.5559 (1.0)          10           1
test_incremental_edit[pytest-zuban]        26.0735 (3.69)      26.7175 (3.44)      26.3351 (3.62)     0.1758 (1.0)       26.3459 (3.65)     0.2007 (1.10)          2;1   37.9721 (0.28)         10           1
test_incremental_edit[pytest-pyrefly]      55.3168 (7.82)      62.2285 (8.02)      58.5314 (8.05)     2.2135 (12.59)     58.4364 (8.09)     2.6986 (14.76)         3;0   17.0848 (0.12)         10           1
test_incremental_edit[pytest-pyright]     458.6860 (64.84)    490.4299 (63.24)    481.3327 (66.21)    8.7184 (49.58)    483.3412 (66.91)    6.7729 (37.04)         2;1    2.0776 (0.02)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```

### Fetch diagnostics

```shell
----------------------------------------------------------------------------------------- benchmark 'black': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[black-ty]           50.3328 (1.0)       53.0911 (1.0)       51.1076 (1.0)      0.9317 (2.27)      50.7881 (1.0)      0.5698 (1.0)           2;2  19.5666 (1.0)          10           1
test_fetch_diagnostics[black-zuban]        68.9572 (1.37)      73.7763 (1.39)      71.2262 (1.39)     1.4690 (3.57)      71.0236 (1.40)     2.1367 (3.75)          2;0  14.0398 (0.72)         10           1
test_fetch_diagnostics[black-pyrefly]     179.8352 (3.57)     181.0037 (3.41)     180.5095 (3.53)     0.4111 (1.0)      180.5079 (3.55)     0.6513 (1.14)          4;0   5.5399 (0.28)         10           1
test_fetch_diagnostics[black-pyright]     299.9607 (5.96)     302.2230 (5.69)     300.9091 (5.89)     0.6684 (1.63)     300.8832 (5.92)     0.6293 (1.10)          3;0   3.3233 (0.17)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'discord.py': 4 tests ------------------------------------------------------------------------------------------
Name (time in ms)                                   Min                 Max                Mean             StdDev              Median                IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[discord.py-ty]           74.2982 (1.0)       80.7309 (1.0)       75.4589 (1.0)       1.9031 (7.55)      74.8744 (1.0)       0.7891 (4.06)          1;1  13.2522 (1.0)          10           1
test_fetch_diagnostics[discord.py-zuban]       177.4120 (2.39)     184.2058 (2.28)     180.0302 (2.39)      2.0807 (8.26)     179.8533 (2.40)      1.9461 (10.03)         3;1   5.5546 (0.42)         10           1
test_fetch_diagnostics[discord.py-pyrefly]     187.9900 (2.53)     188.8244 (2.34)     188.3708 (2.50)      0.2520 (1.0)      188.3499 (2.52)      0.1941 (1.0)           4;2   5.3087 (0.40)         10           1
test_fetch_diagnostics[discord.py-pyright]     621.1201 (8.36)     663.5259 (8.22)     630.2578 (8.35)     12.6775 (50.30)    626.5515 (8.37)     11.5769 (59.64)         1;1   1.5867 (0.12)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------- benchmark 'homeassistant': 4 tests ---------------------------------------------------------------------------------------------
Name (time in ms)                                        Min                   Max                  Mean             StdDev                Median                IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[homeassistant-ty]             76.6800 (1.0)         77.8229 (1.0)         77.3039 (1.0)       0.3333 (1.0)         77.2712 (1.0)       0.4334 (1.0)           3;0  12.9360 (1.0)          10           1
test_fetch_diagnostics[homeassistant-zuban]         214.2382 (2.79)       219.2897 (2.82)       217.0925 (2.81)      1.7237 (5.17)       217.0206 (2.81)      2.0827 (4.81)          4;0   4.6063 (0.36)         10           1
test_fetch_diagnostics[homeassistant-pyrefly]       236.2060 (3.08)       239.4906 (3.08)       237.6687 (3.07)      1.0456 (3.14)       237.4407 (3.07)      1.0302 (2.38)          3;0   4.2075 (0.33)         10           1
test_fetch_diagnostics[homeassistant-pyright]     1,890.3885 (24.65)    1,924.0052 (24.72)    1,905.1369 (24.64)    10.7615 (32.29)    1,903.1950 (24.63)    14.3797 (33.18)         4;0   0.5249 (0.04)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'isort': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median                IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[isort-ty]           38.6526 (1.0)       40.1898 (1.0)       39.1050 (1.0)      0.4339 (1.0)       39.0205 (1.0)       0.3972 (1.0)           2;1  25.5722 (1.0)          10           1
test_fetch_diagnostics[isort-zuban]        39.6183 (1.02)      44.7363 (1.11)      41.2833 (1.06)     1.4294 (3.29)      40.9556 (1.05)      1.3667 (3.44)          2;1  24.2229 (0.95)         10           1
test_fetch_diagnostics[isort-pyrefly]     126.7168 (3.28)     140.7936 (3.50)     134.1324 (3.43)     5.9800 (13.78)    134.6929 (3.45)     11.4701 (28.88)         4;0   7.4553 (0.29)         10           1
test_fetch_diagnostics[isort-pyright]     355.6153 (9.20)     360.0408 (8.96)     358.0638 (9.16)     1.4327 (3.30)     358.1251 (9.18)      2.5620 (6.45)          4;0   2.7928 (0.11)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'jinja': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[jinja-ty]           37.9603 (1.0)       40.4107 (1.0)       38.6343 (1.0)      0.8597 (2.30)      38.2976 (1.0)      0.5245 (1.0)           2;2  25.8837 (1.0)          10           1
test_fetch_diagnostics[jinja-zuban]        85.7727 (2.26)      88.3310 (2.19)      86.9519 (2.25)     0.7278 (1.95)      87.0239 (2.27)     0.7648 (1.46)          2;0  11.5006 (0.44)         10           1
test_fetch_diagnostics[jinja-pyrefly]     125.6743 (3.31)     126.7780 (3.14)     126.3703 (3.27)     0.3741 (1.0)      126.4106 (3.30)     0.6636 (1.27)          4;0   7.9133 (0.31)         10           1
test_fetch_diagnostics[jinja-pyright]     353.2582 (9.31)     361.2105 (8.94)     356.3589 (9.22)     2.3240 (6.21)     355.8286 (9.29)     3.4593 (6.60)          2;0   2.8062 (0.11)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pandas': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers     OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[pandas-ty]          284.9370 (1.0)      307.7051 (1.0)      291.3279 (1.0)      6.6040 (1.47)     288.9951 (1.0)      5.3040 (2.16)          1;1  3.4326 (1.0)          10           1
test_fetch_diagnostics[pandas-pyrefly]     539.1561 (1.89)     562.5021 (1.83)     543.9112 (1.87)     6.9893 (1.55)     541.4131 (1.87)     2.4565 (1.0)           1;2  1.8385 (0.54)         10           1
test_fetch_diagnostics[pandas-pyright]     629.9906 (2.21)     647.6225 (2.10)     639.1170 (2.19)     5.6742 (1.26)     640.4880 (2.22)     9.5839 (3.90)          4;0  1.5647 (0.46)         10           1
test_fetch_diagnostics[pandas-zuban]       666.4379 (2.34)     680.6972 (2.21)     673.7827 (2.31)     4.4995 (1.0)      673.4846 (2.33)     6.0168 (2.45)          3;0  1.4842 (0.43)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

--------------------------------------------------------------------------------------------- benchmark 'prefect': 4 tests ---------------------------------------------------------------------------------------------
Name (time in ms)                                  Min                   Max                  Mean             StdDev                Median                IQR            Outliers     OPS            Rounds  Iterations
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[prefect-ty]            132.9540 (1.0)        137.5047 (1.0)        135.0571 (1.0)       1.3571 (1.0)        134.8216 (1.0)       0.9304 (1.0)           3;2  7.4043 (1.0)          10           1
test_fetch_diagnostics[prefect-pyrefly]       332.9010 (2.50)       467.9147 (3.40)       452.5213 (3.35)     42.0522 (30.99)      465.0061 (3.45)      2.8783 (3.09)          1;1  2.2098 (0.30)         10           1
test_fetch_diagnostics[prefect-zuban]         859.7134 (6.47)       865.6050 (6.30)       863.4421 (6.39)      2.2602 (1.67)       864.5682 (6.41)      3.9808 (4.28)          3;0  1.1582 (0.16)         10           1
test_fetch_diagnostics[prefect-pyright]     1,102.1569 (8.29)     1,130.7971 (8.22)     1,113.3106 (8.24)     10.0063 (7.37)     1,112.3842 (8.25)     16.5983 (17.84)         5;0  0.8982 (0.12)         10           1
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------- benchmark 'pytorch': 4 tests ---------------------------------------------------------------------------------------------
Name (time in ms)                                  Min                   Max                  Mean             StdDev                Median                IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[pytorch-ty]             54.7751 (1.0)         55.7720 (1.0)         55.1586 (1.0)       0.3305 (1.0)         55.0672 (1.0)       0.4232 (1.0)           4;0  18.1296 (1.0)          10           1
test_fetch_diagnostics[pytorch-pyrefly]       116.7863 (2.13)       145.4521 (2.61)       128.6864 (2.33)     14.0053 (42.37)      118.9156 (2.16)     27.4318 (64.82)         4;0   7.7708 (0.43)         10           1
test_fetch_diagnostics[pytorch-pyright]       702.6213 (12.83)      709.5476 (12.72)      705.4807 (12.79)     2.5295 (7.65)       704.5238 (12.79)     4.3440 (10.26)         3;0   1.4175 (0.08)         10           1
test_fetch_diagnostics[pytorch-zuban]       1,825.0715 (33.32)    1,860.6000 (33.36)    1,835.6793 (33.28)     9.9072 (29.97)    1,835.3201 (33.33)     8.8780 (20.98)         2;1   0.5448 (0.03)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'httpx': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[httpx-ty]           35.7440 (1.0)       38.8309 (1.0)       36.4568 (1.0)      1.0139 (1.48)      36.0425 (1.0)      0.4773 (1.0)           2;2  27.4297 (1.0)          10           1
test_fetch_diagnostics[httpx-zuban]        69.2425 (1.94)      71.2874 (1.84)      70.2522 (1.93)     0.6870 (1.0)       70.2971 (1.95)     0.9758 (2.04)          3;0  14.2344 (0.52)         10           1
test_fetch_diagnostics[httpx-pyrefly]     114.3010 (3.20)     118.0325 (3.04)     115.3196 (3.16)     1.1948 (1.74)     114.8530 (3.19)     1.1663 (2.44)          2;1   8.6716 (0.32)         10           1
test_fetch_diagnostics[httpx-pyright]     224.9341 (6.29)     228.4704 (5.88)     226.4147 (6.21)     1.0548 (1.54)     226.3045 (6.28)     1.0174 (2.13)          3;1   4.4167 (0.16)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------------------------------ benchmark 'numpy': 4 tests -----------------------------------------------------------------------------------------------
Name (time in ms)                                 Min                    Max                   Mean             StdDev                 Median                 IQR            Outliers     OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[numpy-ty]             142.2693 (1.0)         143.8616 (1.0)         142.9365 (1.0)       0.5339 (1.0)         142.7967 (1.0)        0.7304 (1.0)           3;0  6.9961 (1.0)          10           1
test_fetch_diagnostics[numpy-pyrefly]        562.9346 (3.96)        568.0607 (3.95)        564.3641 (3.95)      1.4365 (2.69)        564.1055 (3.95)       0.9281 (1.27)          1;1  1.7719 (0.25)         10           1
test_fetch_diagnostics[numpy-pyright]      1,182.4547 (8.31)      1,212.2849 (8.43)      1,199.6223 (8.39)      9.0291 (16.91)     1,198.6239 (8.39)      12.4973 (17.11)         3;0  0.8336 (0.12)         10           1
test_fetch_diagnostics[numpy-zuban]       36,078.9349 (253.60)   36,423.6785 (253.19)   36,193.5729 (253.21)   98.8916 (185.21)   36,198.7695 (253.50)   119.7505 (163.95)        2;1  0.0276 (0.00)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'fastapi': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                                Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[fastapi-ty]           78.7558 (1.0)       79.7227 (1.0)       79.3228 (1.0)      0.3127 (1.0)       79.3389 (1.0)      0.5281 (1.0)           5;0  12.6067 (1.0)          10           1
test_fetch_diagnostics[fastapi-zuban]       171.4969 (2.18)     177.0828 (2.22)     173.4509 (2.19)     1.8097 (5.79)     173.0481 (2.18)     2.5310 (4.79)          3;0   5.7653 (0.46)         10           1
test_fetch_diagnostics[fastapi-pyrefly]     199.6927 (2.54)     201.7180 (2.53)     200.3882 (2.53)     0.5838 (1.87)     200.3402 (2.53)     0.6110 (1.16)          2;1   4.9903 (0.40)         10           1
test_fetch_diagnostics[fastapi-pyright]     457.2369 (5.81)     470.3823 (5.90)     465.9305 (5.87)     3.9981 (12.79)    466.0065 (5.87)     4.5289 (8.58)          3;1   2.1462 (0.17)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'sqlalchemy': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                                   Min                 Max                Mean            StdDev              Median               IQR            Outliers     OPS            Rounds  Iterations
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[sqlalchemy-ty]          173.2508 (1.0)      186.3593 (1.0)      175.9266 (1.0)      3.8622 (2.41)     174.8869 (1.0)      1.7211 (1.10)          1;1  5.6842 (1.0)          10           1
test_fetch_diagnostics[sqlalchemy-pyrefly]     250.0255 (1.44)     256.0001 (1.37)     251.9413 (1.43)     1.6665 (1.04)     251.7372 (1.44)     1.6916 (1.08)          2;1  3.9692 (0.70)         10           1
test_fetch_diagnostics[sqlalchemy-pyright]     270.1789 (1.56)     276.0185 (1.48)     272.7359 (1.55)     1.6008 (1.0)      272.7561 (1.56)     1.5684 (1.0)           2;1  3.6666 (0.65)         10           1
test_fetch_diagnostics[sqlalchemy-zuban]       383.2057 (2.21)     399.6241 (2.14)     386.9370 (2.20)     4.6166 (2.88)     385.5155 (2.20)     2.3762 (1.52)          1;1  2.5844 (0.45)         10           1
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'rich': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[rich-ty]           33.0038 (1.0)       33.5815 (1.0)       33.2016 (1.0)      0.1544 (1.0)       33.1959 (1.0)      0.1199 (1.0)           2;1  30.1190 (1.0)          10           1
test_fetch_diagnostics[rich-zuban]        79.5685 (2.41)      82.3503 (2.45)      80.7725 (2.43)     0.8009 (5.19)      80.6681 (2.43)     0.5338 (4.45)          3;2  12.3804 (0.41)         10           1
test_fetch_diagnostics[rich-pyrefly]      99.5237 (3.02)     115.1077 (3.43)     110.9954 (3.34)     5.6315 (36.47)    113.2185 (3.41)     1.7742 (14.80)         2;2   9.0094 (0.30)         10           1
test_fetch_diagnostics[rich-pyright]     309.8927 (9.39)     314.1458 (9.35)     311.3170 (9.38)     1.3331 (8.63)     310.9984 (9.37)     1.9001 (15.85)         3;0   3.2122 (0.11)         10           1
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'django': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[django-ty]           19.8906 (1.0)       20.3220 (1.0)       20.0754 (1.0)      0.1314 (1.0)       20.1201 (1.0)      0.1841 (1.0)           3;0  49.8123 (1.0)          10           1
test_fetch_diagnostics[django-zuban]        45.0162 (2.26)      47.3812 (2.33)      46.3298 (2.31)     0.7499 (5.71)      46.4050 (2.31)     0.7135 (3.88)          4;1  21.5844 (0.43)         10           1
test_fetch_diagnostics[django-pyrefly]      90.8160 (4.57)      96.1161 (4.73)      94.1640 (4.69)     2.2035 (16.76)     95.3465 (4.74)     4.3802 (23.79)         3;0  10.6198 (0.21)         10           1
test_fetch_diagnostics[django-pyright]     587.8771 (29.56)    610.7550 (30.05)    593.6576 (29.57)    8.6595 (65.88)    589.8123 (29.31)    2.7981 (15.20)         2;2   1.6845 (0.03)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'sympy': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[sympy-ty]           59.1534 (1.0)       60.6989 (1.0)       59.7120 (1.0)      0.4941 (1.0)       59.5327 (1.0)      0.5534 (1.0)           3;0  16.7470 (1.0)          10           1
test_fetch_diagnostics[sympy-pyrefly]     179.4386 (3.03)     183.1834 (3.02)     180.5083 (3.02)     1.0781 (2.18)     180.2387 (3.03)     0.5938 (1.07)          1;1   5.5399 (0.33)         10           1
test_fetch_diagnostics[sympy-zuban]       260.1722 (4.40)     274.6859 (4.53)     265.9684 (4.45)     4.4955 (9.10)     264.4641 (4.44)     7.1645 (12.95)         2;0   3.7598 (0.22)         10           1
test_fetch_diagnostics[sympy-pyright]     392.3544 (6.63)     400.7913 (6.60)     396.7093 (6.64)     2.7972 (5.66)     396.7134 (6.66)     5.3469 (9.66)          4;0   2.5207 (0.15)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'openai': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[openai-ty]           54.0552 (1.0)       55.3471 (1.0)       54.5574 (1.0)      0.3708 (1.0)       54.4829 (1.0)      0.3758 (1.0)           2;1  18.3293 (1.0)          10           1
test_fetch_diagnostics[openai-zuban]       139.0193 (2.57)     143.9898 (2.60)     141.1401 (2.59)     1.4470 (3.90)     140.7476 (2.58)     1.9043 (5.07)          2;0   7.0852 (0.39)         10           1
test_fetch_diagnostics[openai-pyrefly]     188.4392 (3.49)     202.4323 (3.66)     199.4188 (3.66)     5.1057 (13.77)    201.7685 (3.70)     1.2412 (3.30)          2;2   5.0146 (0.27)         10           1
test_fetch_diagnostics[openai-pyright]     513.3347 (9.50)     518.7722 (9.37)     515.7981 (9.45)     2.2311 (6.02)     515.5012 (9.46)     4.6511 (12.38)         5;0   1.9387 (0.11)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pytest': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[pytest-ty]           62.1644 (1.0)       63.2957 (1.0)       62.7462 (1.0)      0.3413 (1.0)       62.7068 (1.0)      0.2576 (1.0)           3;3  15.9372 (1.0)          10           1
test_fetch_diagnostics[pytest-zuban]       132.7784 (2.14)     135.7364 (2.14)     134.2270 (2.14)     1.0887 (3.19)     134.4337 (2.14)     1.9573 (7.60)          5;0   7.4501 (0.47)         10           1
test_fetch_diagnostics[pytest-pyrefly]     183.1395 (2.95)     186.5047 (2.95)     185.1065 (2.95)     1.0400 (3.05)     185.1994 (2.95)     1.2209 (4.74)          4;0   5.4023 (0.34)         10           1
test_fetch_diagnostics[pytest-pyright]     289.3343 (4.65)     291.7467 (4.61)     290.7208 (4.63)     0.7864 (2.30)     290.6446 (4.63)     1.2309 (4.78)          3;0   3.4397 (0.22)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```
