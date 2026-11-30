# Benchmarks

All benchmarks were computed on macOS (Apple M3 Max 16, 128 GB) with the following tool versions:

- [Pyrefly](https://pypi.org/project/pyrefly/) 1.5.0
- [Pyright](https://www.npmjs.com/package/pyright) 1.1.414
- [mypy](https://pypi.org/project/mypy/) 2.4.1
- [ty](https://pypi.org/project/ty/) 0.0.114
- [Zuban](https://pypi.org/project/zuban/) 0.11.1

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
  Time (mean ± σ):      55.4 ms ±   1.4 ms    [User: 334.1 ms, System: 27.8 ms]
  Range (min … max):    52.7 ms …  58.9 ms    38 runs
  Memory (peak RSS):  127.7 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):      87.5 ms ±   3.0 ms    [User: 339.8 ms, System: 38.7 ms]
  Range (min … max):    81.9 ms …  92.5 ms    27 runs
  Memory (peak RSS):  156.4 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     935.7 ms ±   4.6 ms    [User: 908.9 ms, System: 107.6 ms]
  Range (min … max):   928.9 ms … 946.0 ms    10 runs
  Memory (peak RSS):  198.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      1.707 s ±  0.018 s    [User: 3.302 s, System: 0.124 s]
  Range (min … max):    1.686 s …  1.737 s    10 runs
  Memory (peak RSS):  426.0 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     145.4 ms ±   2.7 ms    [User: 477.9 ms, System: 25.6 ms]
  Range (min … max):   140.8 ms … 150.5 ms    17 runs
  Memory (peak RSS):   79.9 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.58 ± 0.07 times faster than Pyrefly
    2.62 ± 0.08 times faster than Zuban
   16.88 ± 0.44 times faster than mypy
   30.80 ± 0.86 times faster than Pyright

-------------------------------------------------------------------------------

discord.py
----------

Benchmark 1: ty
  Time (mean ± σ):      86.8 ms ±   2.3 ms    [User: 912.1 ms, System: 68.0 ms]
  Range (min … max):    84.0 ms …  95.2 ms    27 runs
  Memory (peak RSS):  206.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     108.0 ms ±   4.0 ms    [User: 732.3 ms, System: 56.2 ms]
  Range (min … max):   101.3 ms … 116.7 ms    23 runs
  Memory (peak RSS):  196.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      2.071 s ±  0.015 s    [User: 2.055 s, System: 0.115 s]
  Range (min … max):    2.048 s …  2.094 s    10 runs
  Memory (peak RSS):  279.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      4.009 s ±  0.014 s    [User: 7.779 s, System: 0.214 s]
  Range (min … max):    3.983 s …  4.029 s    10 runs
  Memory (peak RSS):  780.2 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     356.1 ms ±   3.6 ms    [User: 1083.9 ms, System: 38.1 ms]
  Range (min … max):   351.1 ms … 361.3 ms    10 runs
  Memory (peak RSS):  103.4 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.24 ± 0.06 times faster than Pyrefly
    4.10 ± 0.12 times faster than Zuban
   23.86 ± 0.66 times faster than mypy
   46.18 ± 1.25 times faster than Pyright

-------------------------------------------------------------------------------

homeassistant
-------------

Benchmark 1: ty
  Time (mean ± σ):      1.624 s ±  0.051 s    [User: 19.589 s, System: 3.786 s]
  Range (min … max):    1.577 s …  1.738 s    10 runs
  Memory (peak RSS):  3,300 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):      1.718 s ±  0.026 s    [User: 17.555 s, System: 1.804 s]
  Range (min … max):    1.680 s …  1.762 s    10 runs
  Memory (peak RSS):  2,938 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     50.099 s ±  0.160 s    [User: 49.343 s, System: 4.635 s]
  Range (min … max):   49.881 s … 50.319 s    10 runs
  Memory (peak RSS):  4,187 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):    123.721 s ±  6.077 s    [User: 224.641 s, System: 4.702 s]
  Range (min … max):  116.362 s … 136.916 s    10 runs
  Memory (peak RSS):  4,212 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      7.403 s ±  0.047 s    [User: 26.342 s, System: 1.272 s]
  Range (min … max):    7.338 s …  7.482 s    10 runs
  Memory (peak RSS):  1,938 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.06 ± 0.04 times faster than Pyrefly
    4.56 ± 0.15 times faster than Zuban
   30.84 ± 0.97 times faster than mypy
   76.17 ± 4.43 times faster than Pyright

-------------------------------------------------------------------------------

isort
-----

Benchmark 1: ty
  Time (mean ± σ):      51.3 ms ±   1.3 ms    [User: 156.1 ms, System: 14.9 ms]
  Range (min … max):    49.2 ms …  54.5 ms    40 runs
  Memory (peak RSS):   83.8 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):      73.5 ms ±   1.2 ms    [User: 179.9 ms, System: 34.2 ms]
  Range (min … max):    71.3 ms …  76.6 ms    31 runs
  Memory (peak RSS):  101.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     438.7 ms ±   3.2 ms    [User: 402.8 ms, System: 57.5 ms]
  Range (min … max):   434.6 ms … 445.2 ms    10 runs
  Memory (peak RSS):  120.7 MiB

Benchmark 4: Pyright
  Time (mean ± σ):      1.627 s ±  0.010 s    [User: 2.974 s, System: 0.084 s]
  Range (min … max):    1.607 s …  1.641 s    10 runs
  Memory (peak RSS):  294.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      68.2 ms ±   1.7 ms    [User: 252.6 ms, System: 17.8 ms]
  Range (min … max):    64.3 ms …  71.3 ms    33 runs
  Memory (peak RSS):   56.2 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.33 ± 0.05 times faster than Zuban
    1.43 ± 0.04 times faster than Pyrefly
    8.56 ± 0.22 times faster than mypy
   31.72 ± 0.80 times faster than Pyright

-------------------------------------------------------------------------------

jinja
-----

Benchmark 1: ty
  Time (mean ± σ):      39.6 ms ±   1.3 ms    [User: 196.0 ms, System: 16.1 ms]
  Range (min … max):    37.7 ms …  43.1 ms    49 runs
  Memory (peak RSS):   93.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):      59.8 ms ±   1.4 ms    [User: 175.3 ms, System: 30.4 ms]
  Range (min … max):    57.7 ms …  63.3 ms    35 runs
  Memory (peak RSS):   99.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     528.0 ms ±   2.8 ms    [User: 503.9 ms, System: 62.8 ms]
  Range (min … max):   524.0 ms … 532.2 ms    10 runs
  Memory (peak RSS):  137.5 MiB

Benchmark 4: Pyright
  Time (mean ± σ):      1.173 s ±  0.008 s    [User: 2.365 s, System: 0.079 s]
  Range (min … max):    1.157 s …  1.185 s    10 runs
  Memory (peak RSS):  318.2 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      84.3 ms ±   2.4 ms    [User: 307.3 ms, System: 18.7 ms]
  Range (min … max):    80.0 ms …  88.0 ms    28 runs
  Memory (peak RSS):   60.8 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.51 ± 0.06 times faster than Pyrefly
    2.13 ± 0.09 times faster than Zuban
   13.35 ± 0.44 times faster than mypy
   29.65 ± 0.99 times faster than Pyright

-------------------------------------------------------------------------------

pandas
------

Benchmark 1: ty
  Time (mean ± σ):     259.1 ms ±   5.7 ms    [User: 3228.8 ms, System: 202.2 ms]
  Range (min … max):   251.7 ms … 269.5 ms    10 runs
  Memory (peak RSS):  572.4 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     549.5 ms ±  35.5 ms    [User: 4779.1 ms, System: 132.9 ms]
  Range (min … max):   450.6 ms … 573.6 ms    10 runs
  Memory (peak RSS):  558.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     10.260 s ±  0.031 s    [User: 10.399 s, System: 0.379 s]
  Range (min … max):   10.204 s … 10.311 s    10 runs
  Memory (peak RSS):  927.8 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):     15.830 s ±  0.048 s    [User: 24.708 s, System: 0.624 s]
  Range (min … max):   15.785 s … 15.918 s    10 runs
  Memory (peak RSS):  2,488 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      1.412 s ±  0.009 s    [User: 3.586 s, System: 0.105 s]
  Range (min … max):    1.398 s …  1.426 s    10 runs
  Memory (peak RSS):  306.6 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    2.12 ± 0.14 times faster than Pyrefly
    5.45 ± 0.12 times faster than Zuban
   39.60 ± 0.87 times faster than mypy
   61.10 ± 1.35 times faster than Pyright

-------------------------------------------------------------------------------

pandas-stubs
------------

Benchmark 1: ty
  Time (mean ± σ):      58.6 ms ±   1.6 ms    [User: 274.2 ms, System: 37.8 ms]
  Range (min … max):    56.5 ms …  63.6 ms    37 runs
  Memory (peak RSS):  150.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     117.4 ms ±   1.3 ms    [User: 416.7 ms, System: 61.5 ms]
  Range (min … max):   115.0 ms … 119.7 ms    21 runs
  Memory (peak RSS):  236.4 MiB

Benchmark 3: mypy
  Time (mean ± σ):      4.577 s ±  0.024 s    [User: 4.586 s, System: 0.269 s]
  Range (min … max):    4.541 s …  4.628 s    10 runs
  Memory (peak RSS):  617.4 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      2.166 s ±  0.011 s    [User: 4.173 s, System: 0.134 s]
  Range (min … max):    2.151 s …  2.182 s    10 runs
  Memory (peak RSS):  552.6 MiB

Benchmark 5: Zuban
  Time (mean ± σ):     270.6 ms ±   2.6 ms    [User: 651.0 ms, System: 34.1 ms]
  Range (min … max):   266.3 ms … 274.4 ms    10 runs
  Memory (peak RSS):   96.1 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    2.00 ± 0.06 times faster than Pyrefly
    4.62 ± 0.13 times faster than Zuban
   36.95 ± 1.03 times faster than Pyright
   78.10 ± 2.18 times faster than mypy

-------------------------------------------------------------------------------

prefect
-------

Benchmark 1: ty
  Time (mean ± σ):      79.4 ms ±   1.5 ms    [User: 516.1 ms, System: 44.6 ms]
  Range (min … max):    77.0 ms …  82.9 ms    29 runs
  Memory (peak RSS):  216.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     163.1 ms ±   4.1 ms    [User: 1102.6 ms, System: 87.1 ms]
  Range (min … max):   157.3 ms … 169.8 ms    16 runs
  Memory (peak RSS):  299.7 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      6.866 s ±  0.021 s    [User: 7.030 s, System: 0.464 s]
  Range (min … max):    6.815 s …  6.888 s    10 runs
  Memory (peak RSS):  838.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      2.813 s ±  0.021 s    [User: 5.538 s, System: 0.186 s]
  Range (min … max):    2.772 s …  2.851 s    10 runs
  Memory (peak RSS):  761.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     979.6 ms ±   5.1 ms    [User: 1442.8 ms, System: 55.3 ms]
  Range (min … max):   971.6 ms … 988.8 ms    10 runs
  Memory (peak RSS):  223.3 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    2.05 ± 0.06 times faster than Pyrefly
   12.33 ± 0.24 times faster than Zuban
   35.41 ± 0.71 times faster than Pyright
   86.43 ± 1.62 times faster than mypy

-------------------------------------------------------------------------------

pytorch
-------

Benchmark 1: ty
  Time (mean ± σ):     898.0 ms ±   4.0 ms    [User: 11804.9 ms, System: 1042.6 ms]
  Range (min … max):   892.8 ms … 905.8 ms    10 runs
  Memory (peak RSS):  1,523 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     770.6 ms ±  20.8 ms    [User: 9442.9 ms, System: 273.9 ms]
  Range (min … max):   742.5 ms … 802.9 ms    10 runs
  Memory (peak RSS):  820.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     25.290 s ±  0.062 s    [User: 25.573 s, System: 0.650 s]
  Range (min … max):   25.170 s … 25.369 s    10 runs
  Memory (peak RSS):  1,859 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):     66.724 s ±  1.037 s    [User: 108.965 s, System: 1.952 s]
  Range (min … max):   64.403 s … 68.305 s    10 runs
  Memory (peak RSS):  4,090 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      3.475 s ±  0.036 s    [User: 14.523 s, System: 0.389 s]
  Range (min … max):    3.420 s …  3.513 s    10 runs
  Memory (peak RSS):  754.7 MiB

  Warning: Ignoring non-zero exit code.

Summary
  Pyrefly ran
    1.17 ± 0.03 times faster than ty
    4.51 ± 0.13 times faster than Zuban
   32.82 ± 0.89 times faster than mypy
   86.59 ± 2.69 times faster than Pyright

-------------------------------------------------------------------------------

httpx
-----

Benchmark 1: ty
  Time (mean ± σ):      50.9 ms ±   1.1 ms    [User: 161.7 ms, System: 17.6 ms]
  Range (min … max):    49.3 ms …  53.4 ms    41 runs
  Memory (peak RSS):   97.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):      89.1 ms ±   2.7 ms    [User: 185.2 ms, System: 36.9 ms]
  Range (min … max):    86.5 ms …  96.5 ms    26 runs
  Memory (peak RSS):  126.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     864.9 ms ±   6.7 ms    [User: 827.2 ms, System: 118.4 ms]
  Range (min … max):   853.7 ms … 871.6 ms    10 runs
  Memory (peak RSS):  190.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):     946.7 ms ±   7.7 ms    [User: 1838.7 ms, System: 85.4 ms]
  Range (min … max):   938.0 ms … 961.1 ms    10 runs
  Memory (peak RSS):  363.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     104.8 ms ±   2.0 ms    [User: 270.6 ms, System: 19.1 ms]
  Range (min … max):   101.7 ms … 110.6 ms    24 runs
  Memory (peak RSS):   66.7 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.75 ± 0.06 times faster than Pyrefly
    2.06 ± 0.06 times faster than Zuban
   17.00 ± 0.38 times faster than mypy
   18.61 ± 0.42 times faster than Pyright

-------------------------------------------------------------------------------

numpy
-----

Benchmark 1: ty
  Time (mean ± σ):     142.7 ms ±   3.8 ms    [User: 852.4 ms, System: 85.9 ms]
  Range (min … max):   136.7 ms … 151.6 ms    18 runs
  Memory (peak RSS):  259.7 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     318.9 ms ±   3.0 ms    [User: 1458.6 ms, System: 74.8 ms]
  Range (min … max):   315.2 ms … 324.4 ms    10 runs
  Memory (peak RSS):  451.8 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):     81.154 s ±  0.383 s    [User: 80.929 s, System: 0.322 s]
  Range (min … max):   80.771 s … 81.867 s    10 runs
  Memory (peak RSS):  643.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):     21.156 s ±  0.086 s    [User: 26.434 s, System: 0.490 s]
  Range (min … max):   21.052 s … 21.342 s    10 runs
  Memory (peak RSS):  1,509 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Root preflight timed out after 600 seconds.

Summary
  ty ran
     2.23 ±  0.06 times faster than Pyrefly
   148.22 ±  3.95 times faster than Pyright
   568.56 ± 15.22 times faster than mypy

-------------------------------------------------------------------------------

fastapi
-------

Benchmark 1: ty
  Time (mean ± σ):      59.9 ms ±   1.0 ms    [User: 282.8 ms, System: 27.5 ms]
  Range (min … max):    58.0 ms …  61.9 ms    36 runs
  Memory (peak RSS):  138.2 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     106.6 ms ±   2.6 ms    [User: 404.1 ms, System: 52.0 ms]
  Range (min … max):   102.1 ms … 110.0 ms    22 runs
  Memory (peak RSS):  168.4 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      1.845 s ±  0.014 s    [User: 1.842 s, System: 0.221 s]
  Range (min … max):    1.831 s …  1.870 s    10 runs
  Memory (peak RSS):  334.0 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      2.219 s ±  0.010 s    [User: 4.159 s, System: 0.144 s]
  Range (min … max):    2.203 s …  2.241 s    10 runs
  Memory (peak RSS):  494.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     191.3 ms ±   2.3 ms    [User: 593.8 ms, System: 31.8 ms]
  Range (min … max):   186.7 ms … 194.2 ms    14 runs
  Memory (peak RSS):   88.9 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.78 ± 0.05 times faster than Pyrefly
    3.20 ± 0.07 times faster than Zuban
   30.82 ± 0.58 times faster than mypy
   37.07 ± 0.65 times faster than Pyright

-------------------------------------------------------------------------------

sqlalchemy
----------

Benchmark 1: ty
  Time (mean ± σ):     194.9 ms ±   2.5 ms    [User: 2469.7 ms, System: 135.7 ms]
  Range (min … max):   189.9 ms … 199.5 ms    13 runs
  Memory (peak RSS):  380.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     196.1 ms ±   5.8 ms    [User: 1702.9 ms, System: 68.9 ms]
  Range (min … max):   184.0 ms … 203.8 ms    13 runs
  Memory (peak RSS):  270.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      3.897 s ±  0.012 s    [User: 3.913 s, System: 0.151 s]
  Range (min … max):    3.874 s …  3.913 s    10 runs
  Memory (peak RSS):  422.9 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      9.760 s ±  0.086 s    [User: 15.875 s, System: 0.409 s]
  Range (min … max):    9.650 s …  9.902 s    10 runs
  Memory (peak RSS):  1,445 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     651.9 ms ±   9.0 ms    [User: 2338.8 ms, System: 66.4 ms]
  Range (min … max):   633.9 ms … 665.2 ms    10 runs
  Memory (peak RSS):  168.8 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.01 ± 0.03 times faster than Pyrefly
    3.34 ± 0.06 times faster than Zuban
   19.99 ± 0.26 times faster than mypy
   50.08 ± 0.78 times faster than Pyright

-------------------------------------------------------------------------------

rich
----

Benchmark 1: ty
  Time (mean ± σ):      45.0 ms ±   2.3 ms    [User: 306.0 ms, System: 30.5 ms]
  Range (min … max):    41.4 ms …  51.1 ms    44 runs
  Memory (peak RSS):  119.3 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):      79.7 ms ±   4.3 ms    [User: 293.6 ms, System: 41.8 ms]
  Range (min … max):    71.1 ms …  90.2 ms    30 runs
  Memory (peak RSS):  129.2 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      1.245 s ±  0.017 s    [User: 1.176 s, System: 0.176 s]
  Range (min … max):    1.228 s …  1.284 s    10 runs
  Memory (peak RSS):  226.8 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      2.544 s ±  0.032 s    [User: 4.578 s, System: 0.152 s]
  Range (min … max):    2.498 s …  2.587 s    10 runs
  Memory (peak RSS):  498.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     134.0 ms ±   2.8 ms    [User: 557.9 ms, System: 29.5 ms]
  Range (min … max):   127.5 ms … 137.7 ms    18 runs
  Memory (peak RSS):   80.0 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.77 ± 0.13 times faster than Pyrefly
    2.98 ± 0.17 times faster than Zuban
   27.68 ± 1.47 times faster than mypy
   56.54 ± 2.99 times faster than Pyright

-------------------------------------------------------------------------------

django
------

Benchmark 1: ty
  Time (mean ± σ):     191.3 ms ±   3.4 ms    [User: 1786.6 ms, System: 659.7 ms]
  Range (min … max):   185.4 ms … 197.2 ms    14 runs
  Memory (peak RSS):  299.3 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     191.9 ms ±   5.5 ms    [User: 1263.6 ms, System: 504.4 ms]
  Range (min … max):   178.8 ms … 200.1 ms    14 runs
  Memory (peak RSS):  220.7 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      2.591 s ±  0.040 s    [User: 2.415 s, System: 0.315 s]
  Range (min … max):    2.516 s …  2.648 s    10 runs
  Memory (peak RSS):  325.0 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      6.970 s ±  0.032 s    [User: 11.549 s, System: 0.518 s]
  Range (min … max):    6.895 s …  7.009 s    10 runs
  Memory (peak RSS):  1,230 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     525.9 ms ±   8.3 ms    [User: 2335.8 ms, System: 155.0 ms]
  Range (min … max):   510.0 ms … 537.4 ms    10 runs
  Memory (peak RSS):  179.7 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.00 ± 0.03 times faster than Pyrefly
    2.75 ± 0.06 times faster than Zuban
   13.54 ± 0.32 times faster than mypy
   36.44 ± 0.66 times faster than Pyright

-------------------------------------------------------------------------------

sympy
-----

Benchmark 1: ty
  Time (mean ± σ):     422.1 ms ±   3.2 ms    [User: 5445.9 ms, System: 575.5 ms]
  Range (min … max):   418.6 ms … 427.7 ms    10 runs
  Memory (peak RSS):  683.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     332.3 ms ±   5.0 ms    [User: 3686.7 ms, System: 119.0 ms]
  Range (min … max):   323.3 ms … 338.1 ms    10 runs
  Memory (peak RSS):  432.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      6.659 s ±  0.030 s    [User: 6.708 s, System: 0.238 s]
  Range (min … max):    6.617 s …  6.718 s    10 runs
  Memory (peak RSS):  662.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):     30.003 s ±  0.133 s    [User: 42.777 s, System: 1.024 s]
  Range (min … max):   29.794 s … 30.179 s    10 runs
  Memory (peak RSS):  3,369 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):      1.189 s ±  0.019 s    [User: 5.195 s, System: 0.144 s]
  Range (min … max):    1.147 s …  1.209 s    10 runs
  Memory (peak RSS):  297.8 MiB

  Warning: Ignoring non-zero exit code.

Summary
  Pyrefly ran
    1.27 ± 0.02 times faster than ty
    3.58 ± 0.08 times faster than Zuban
   20.04 ± 0.31 times faster than mypy
   90.30 ± 1.42 times faster than Pyright

-------------------------------------------------------------------------------

openai
------

Benchmark 1: ty
  Time (mean ± σ):     182.8 ms ±   2.9 ms    [User: 1622.1 ms, System: 509.8 ms]
  Range (min … max):   177.3 ms … 187.9 ms    14 runs
  Memory (peak RSS):  308.3 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     296.1 ms ±   6.9 ms    [User: 2194.0 ms, System: 158.9 ms]
  Range (min … max):   285.6 ms … 306.2 ms    10 runs
  Memory (peak RSS):  370.4 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      6.708 s ±  0.057 s    [User: 6.573 s, System: 0.474 s]
  Range (min … max):    6.650 s …  6.838 s    10 runs
  Memory (peak RSS):  651.5 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      8.155 s ±  0.033 s    [User: 12.688 s, System: 0.494 s]
  Range (min … max):    8.081 s …  8.200 s    10 runs
  Memory (peak RSS):  1,410 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     859.9 ms ±   9.3 ms    [User: 2485.7 ms, System: 118.3 ms]
  Range (min … max):   847.7 ms … 871.1 ms    10 runs
  Memory (peak RSS):  209.0 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.62 ± 0.05 times faster than Pyrefly
    4.71 ± 0.09 times faster than Zuban
   36.70 ± 0.67 times faster than mypy
   44.62 ± 0.74 times faster than Pyright

-------------------------------------------------------------------------------

pytest
------

Benchmark 1: ty
  Time (mean ± σ):     100.7 ms ±   3.9 ms    [User: 1026.4 ms, System: 76.6 ms]
  Range (min … max):    92.6 ms … 107.6 ms    23 runs
  Memory (peak RSS):  239.2 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 2: Pyrefly
  Time (mean ± σ):     164.0 ms ±  12.4 ms    [User: 884.6 ms, System: 60.6 ms]
  Range (min … max):   136.9 ms … 180.0 ms    15 runs
  Memory (peak RSS):  238.1 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 3: mypy
  Time (mean ± σ):      2.330 s ±  0.015 s    [User: 2.324 s, System: 0.183 s]
  Range (min … max):    2.307 s …  2.351 s    10 runs
  Memory (peak RSS):  372.0 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 4: Pyright
  Time (mean ± σ):      4.570 s ±  0.028 s    [User: 8.523 s, System: 0.262 s]
  Range (min … max):    4.509 s …  4.615 s    10 runs
  Memory (peak RSS):  911.6 MiB

  Warning: Ignoring non-zero exit code.

Benchmark 5: Zuban
  Time (mean ± σ):     588.3 ms ±   6.5 ms    [User: 1712.2 ms, System: 61.5 ms]
  Range (min … max):   574.4 ms … 598.2 ms    10 runs
  Memory (peak RSS):  165.9 MiB

  Warning: Ignoring non-zero exit code.

Summary
  ty ran
    1.63 ± 0.14 times faster than Pyrefly
    5.84 ± 0.23 times faster than Zuban
   23.14 ± 0.90 times faster than mypy
   45.40 ± 1.77 times faster than Pyright
```

## LSP

### Incremental edit

Zuban's server crashed on the incremental edits in discord.py, NumPy, and PyTorch.

```shell
---------------------------------------------------------------------------------------- benchmark 'black': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[black-ty]           10.7005 (1.0)       11.1360 (1.0)       10.8573 (1.0)      0.1341 (1.0)       10.8383 (1.0)      0.1607 (1.0)           3;0  92.1040 (1.0)          10           1
test_incremental_edit[black-zuban]        18.0803 (1.69)      18.5316 (1.66)      18.3040 (1.69)     0.1781 (1.33)      18.3180 (1.69)     0.3700 (2.30)          5;0  54.6329 (0.59)         10           1
test_incremental_edit[black-pyrefly]      85.5620 (8.00)      86.4404 (7.76)      85.9446 (7.92)     0.3300 (2.46)      85.8722 (7.92)     0.6079 (3.78)          4;0  11.6354 (0.13)         10           1
test_incremental_edit[black-pyright]     541.4142 (50.60)    558.0431 (50.11)    546.1601 (50.30)    4.9904 (37.20)    545.3965 (50.32)    6.0895 (37.90)         1;1   1.8310 (0.02)         10           1
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'discord.py': 3 tests -----------------------------------------------------------------------------------------
Name (time in ms)                                  Min                 Max                Mean             StdDev              Median                IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[discord.py-ty]           16.3611 (1.0)       16.9355 (1.0)       16.5657 (1.0)       0.2002 (1.0)       16.5374 (1.0)       0.2812 (1.0)           3;0  60.3657 (1.0)          10           1
test_incremental_edit[discord.py-pyrefly]      67.4441 (4.12)      74.1160 (4.38)      70.2068 (4.24)      2.5083 (12.53)     69.2979 (4.19)      4.7725 (16.97)         3;0  14.2436 (0.24)         10           1
test_incremental_edit[discord.py-pyright]     506.0014 (30.93)    538.5856 (31.80)    517.0574 (31.21)    11.6091 (57.99)    512.6133 (31.00)    16.7203 (59.47)         2;0   1.9340 (0.03)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'homeassistant': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                                     Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[homeassistant-ty]           18.2350 (1.0)       20.7145 (1.0)       18.7021 (1.0)      0.7177 (5.51)      18.5019 (1.0)      0.2135 (1.02)          1;1  53.4700 (1.0)          10           1
test_incremental_edit[homeassistant-zuban]        60.3078 (3.31)      60.6900 (2.93)      60.5242 (3.24)     0.1301 (1.0)       60.5640 (3.27)     0.2102 (1.0)           5;0  16.5223 (0.31)         10           1
test_incremental_edit[homeassistant-pyrefly]      70.3907 (3.86)      83.3544 (4.02)      76.1492 (4.07)     4.4970 (34.56)     76.4787 (4.13)     6.7773 (32.25)         4;0  13.1321 (0.25)         10           1
test_incremental_edit[homeassistant-pyright]     567.4342 (31.12)    584.7598 (28.23)    574.9478 (30.74)    4.8805 (37.50)    574.4593 (31.05)    5.7568 (27.39)         2;0   1.7393 (0.03)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'isort': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[isort-zuban]         5.5464 (1.0)        5.7539 (1.0)        5.6598 (1.0)      0.0797 (1.0)        5.6912 (1.0)      0.1330 (1.0)           4;0  176.6861 (1.0)          10           1
test_incremental_edit[isort-ty]           13.6135 (2.45)      14.0507 (2.44)      13.7694 (2.43)     0.1656 (2.08)      13.7274 (2.41)     0.2171 (1.63)          2;0   72.6250 (0.41)         10           1
test_incremental_edit[isort-pyrefly]      49.3014 (8.89)      56.6870 (9.85)      52.4801 (9.27)     2.9388 (36.85)     51.2875 (9.01)     5.1864 (39.00)         4;0   19.0548 (0.11)         10           1
test_incremental_edit[isort-pyright]     417.6673 (75.30)    426.5588 (74.13)    422.6032 (74.67)    2.5661 (32.18)    422.4256 (74.22)    3.0537 (22.96)         3;0    2.3663 (0.01)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'jinja': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean             StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[jinja-ty]            7.5377 (1.0)        7.8277 (1.0)        7.6646 (1.0)       0.0894 (1.0)        7.6497 (1.0)      0.1130 (1.0)           3;0  130.4696 (1.0)          10           1
test_incremental_edit[jinja-zuban]        19.4554 (2.58)      19.9673 (2.55)      19.6894 (2.57)      0.1669 (1.87)      19.7160 (2.58)     0.1935 (1.71)          4;0   50.7888 (0.39)         10           1
test_incremental_edit[jinja-pyrefly]      52.9328 (7.02)      62.2345 (7.95)      57.4712 (7.50)      2.9434 (32.91)     58.4407 (7.64)     4.7145 (41.71)         4;0   17.4000 (0.13)         10           1
test_incremental_edit[jinja-pyright]     497.8628 (66.05)    527.7461 (67.42)    505.6978 (65.98)    10.1145 (113.09)   502.5391 (65.69)    6.8413 (60.52)         2;2    1.9775 (0.02)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pandas': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median                IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[pandas-ty]           22.5264 (1.0)       25.1724 (1.0)       23.1461 (1.0)      0.7527 (1.0)       22.9739 (1.0)       0.4085 (1.0)           1;1  43.2039 (1.0)          10           1
test_incremental_edit[pandas-pyrefly]     159.5779 (7.08)     171.7353 (6.82)     164.4765 (7.11)     3.8127 (5.07)     164.0078 (7.14)      5.7012 (13.96)         3;0   6.0799 (0.14)         10           1
test_incremental_edit[pandas-zuban]       249.0503 (11.06)    252.2897 (10.02)    249.6271 (10.78)    0.9798 (1.30)     249.2763 (10.85)     0.4998 (1.22)          1;1   4.0060 (0.09)         10           1
test_incremental_edit[pandas-pyright]     676.3189 (30.02)    696.1398 (27.65)    687.7869 (29.72)    6.6976 (8.90)     685.8409 (29.85)    11.0709 (27.10)         3;0   1.4539 (0.03)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'prefect': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[prefect-ty]            5.9920 (1.0)        6.3385 (1.0)        6.1601 (1.0)      0.1061 (1.0)        6.1707 (1.0)      0.1129 (1.0)           4;0  162.3339 (1.0)          10           1
test_incremental_edit[prefect-pyrefly]      50.8644 (8.49)      57.7295 (9.11)      54.1734 (8.79)     2.8670 (27.01)     54.8586 (8.89)     5.5305 (49.00)         5;0   18.4592 (0.11)         10           1
test_incremental_edit[prefect-zuban]       152.5483 (25.46)    159.2227 (25.12)    154.4048 (25.07)    1.8941 (17.85)    153.9012 (24.94)    0.5419 (4.80)          1;3    6.4765 (0.04)         10           1
test_incremental_edit[prefect-pyright]     668.6567 (111.59)   680.4841 (107.36)   677.0651 (109.91)   3.5590 (33.54)    678.1174 (109.89)   4.1178 (36.48)         1;1    1.4770 (0.01)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'pytorch': 3 tests ----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[pytorch-ty]            2.9336 (1.0)        3.2227 (1.0)        3.0783 (1.0)      0.0970 (1.0)        3.0826 (1.0)      0.1135 (1.0)           4;0  324.8515 (1.0)          10           1
test_incremental_edit[pytorch-pyrefly]      19.0341 (6.49)      24.9780 (7.75)      21.1336 (6.87)     1.9804 (20.42)     20.5433 (6.66)     2.4651 (21.71)         3;0   47.3181 (0.15)         10           1
test_incremental_edit[pytorch-pyright]     404.7885 (137.98)   418.9488 (130.00)   413.0485 (134.18)   5.2972 (54.62)    414.4339 (134.44)   9.6625 (85.10)         3;0    2.4210 (0.01)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'httpx': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[httpx-ty]            4.6831 (1.0)        4.9799 (1.0)        4.8735 (1.0)      0.1017 (1.0)        4.8881 (1.0)       0.1498 (1.15)          3;0  205.1920 (1.0)          10           1
test_incremental_edit[httpx-zuban]         9.3845 (2.00)       9.7070 (1.95)       9.5512 (1.96)     0.1063 (1.05)       9.5521 (1.95)      0.1308 (1.0)           4;0  104.6987 (0.51)         10           1
test_incremental_edit[httpx-pyrefly]      41.7158 (8.91)      51.0149 (10.24)     46.6607 (9.57)     3.0003 (29.50)     46.3742 (9.49)      3.1042 (23.73)         3;0   21.4313 (0.10)         10           1
test_incremental_edit[httpx-pyright]     412.8685 (88.16)    439.5425 (88.26)    425.5408 (87.32)    8.0759 (79.40)    425.5614 (87.06)    13.2260 (101.12)        2;0    2.3500 (0.01)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

-------------------------------------------------------------------------------------------- benchmark 'numpy': 3 tests --------------------------------------------------------------------------------------------
Name (time in ms)                               Min                   Max                  Mean            StdDev                Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[numpy-ty]             14.6650 (1.0)         15.2433 (1.0)         14.9504 (1.0)      0.1744 (1.0)         14.9187 (1.0)      0.2318 (1.0)           3;0  66.8878 (1.0)          10           1
test_incremental_edit[numpy-pyrefly]       193.8291 (13.22)      207.6212 (13.62)      201.1836 (13.46)    5.4195 (31.07)      201.4430 (13.50)    9.4695 (40.85)         4;0   4.9706 (0.07)         10           1
test_incremental_edit[numpy-pyright]     1,183.3141 (80.69)    1,199.9435 (78.72)    1,191.4894 (79.70)    5.1387 (29.46)    1,192.3616 (79.92)    7.7729 (33.53)         2;0   0.8393 (0.01)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'fastapi': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[fastapi-ty]            5.6013 (1.0)        5.8028 (1.0)        5.7203 (1.0)      0.0657 (1.0)        5.7345 (1.0)      0.1010 (1.0)           4;0  174.8151 (1.0)          10           1
test_incremental_edit[fastapi-zuban]         8.1610 (1.46)       8.6133 (1.48)       8.4235 (1.47)     0.1329 (2.02)       8.4108 (1.47)     0.1864 (1.84)          2;0  118.7158 (0.68)         10           1
test_incremental_edit[fastapi-pyrefly]      57.9320 (10.34)     66.7342 (11.50)     61.3424 (10.72)    2.9045 (44.24)     60.2725 (10.51)    4.6835 (46.35)         3;0   16.3019 (0.09)         10           1
test_incremental_edit[fastapi-pyright]     608.2381 (108.59)   620.9877 (107.02)   616.1883 (107.72)   5.0504 (76.92)    618.2995 (107.82)   7.7767 (76.97)         2;0    1.6229 (0.01)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'sqlalchemy': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                                  Min                 Max                Mean            StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[sqlalchemy-ty]            8.1836 (1.0)        8.4360 (1.0)        8.2569 (1.0)      0.0983 (1.0)        8.2126 (1.0)       0.0733 (1.0)           2;2  121.1105 (1.0)          10           1
test_incremental_edit[sqlalchemy-pyrefly]      70.5493 (8.62)      79.0664 (9.37)      74.9031 (9.07)     3.4825 (35.42)     75.4013 (9.18)      6.7639 (92.34)         4;0   13.3506 (0.11)         10           1
test_incremental_edit[sqlalchemy-zuban]       187.3019 (22.89)    188.7218 (22.37)    187.9137 (22.76)    0.4184 (4.26)     187.9442 (22.88)     0.6942 (9.48)          4;0    5.3216 (0.04)         10           1
test_incremental_edit[sqlalchemy-pyright]     625.2622 (76.40)    647.8601 (76.80)    636.0352 (77.03)    8.5256 (86.72)    635.5592 (77.39)    16.1586 (220.59)        5;0    1.5722 (0.01)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'rich': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                            Min                 Max                Mean            StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[rich-ty]            4.2632 (1.0)        4.6212 (1.0)        4.4022 (1.0)      0.1015 (1.0)        4.3638 (1.0)       0.0993 (1.0)           2;1  227.1596 (1.0)          10           1
test_incremental_edit[rich-zuban]        12.5847 (2.95)      13.0254 (2.82)      12.7814 (2.90)     0.1291 (1.27)      12.7678 (2.93)      0.1107 (1.12)          3;1   78.2387 (0.34)         10           1
test_incremental_edit[rich-pyrefly]      20.9264 (4.91)      36.9239 (7.99)      32.0167 (7.27)     4.5589 (44.93)     31.5035 (7.22)      4.2845 (43.15)         2;1   31.2337 (0.14)         10           1
test_incremental_edit[rich-pyright]     428.8295 (100.59)   446.8016 (96.69)    437.9478 (99.48)    6.7171 (66.20)    436.4934 (100.03)   10.5278 (106.03)        4;0    2.2834 (0.01)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'django': 4 tests ------------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean             StdDev              Median                IQR            Outliers       OPS            Rounds  Iterations
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[django-zuban]         1.7172 (1.0)        1.9415 (1.0)        1.8410 (1.0)       0.0667 (1.0)        1.8504 (1.0)       0.1039 (1.0)           2;0  543.1720 (1.0)          10           1
test_incremental_edit[django-ty]            3.0009 (1.75)       3.2190 (1.66)       3.1328 (1.70)      0.0833 (1.25)       3.1748 (1.72)      0.1460 (1.40)          4;0  319.1999 (0.59)         10           1
test_incremental_edit[django-pyrefly]      19.8939 (11.59)     24.3271 (12.53)     22.4331 (12.19)     1.8040 (27.03)     23.0950 (12.48)     3.4262 (32.97)         4;0   44.5770 (0.08)         10           1
test_incremental_edit[django-pyright]     335.8365 (195.57)   380.8666 (196.17)   354.8436 (192.74)   19.6052 (293.77)   345.0954 (186.50)   38.2102 (367.70)        3;0    2.8181 (0.01)         10           1
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'sympy': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[sympy-ty]            2.9103 (1.0)        3.1108 (1.0)        2.9972 (1.0)      0.0764 (1.0)        2.9704 (1.0)      0.1282 (1.0)           3;0  333.6396 (1.0)          10           1
test_incremental_edit[sympy-pyrefly]      29.0864 (9.99)      37.6885 (12.12)     34.3305 (11.45)    2.7554 (36.07)     35.2490 (11.87)    4.6363 (36.16)         2;0   29.1286 (0.09)         10           1
test_incremental_edit[sympy-zuban]        57.7040 (19.83)     58.6123 (18.84)     57.9056 (19.32)    0.2665 (3.49)      57.8552 (19.48)    0.1801 (1.40)          1;1   17.2695 (0.05)         10           1
test_incremental_edit[sympy-pyright]     475.3195 (163.32)   489.6995 (157.42)   485.2316 (161.89)   4.6482 (60.85)    486.8438 (163.90)   5.6808 (44.31)         2;0    2.0609 (0.01)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'openai': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[openai-zuban]         3.3481 (1.0)        3.6775 (1.0)        3.4651 (1.0)      0.0947 (1.03)       3.4455 (1.0)      0.1065 (1.0)           2;1  288.5951 (1.0)          10           1
test_incremental_edit[openai-ty]            3.5423 (1.06)       3.8020 (1.03)       3.6776 (1.06)     0.0920 (1.0)        3.6912 (1.07)     0.1723 (1.62)          5;0  271.9171 (0.94)         10           1
test_incremental_edit[openai-pyrefly]      35.9081 (10.72)     46.2016 (12.56)     42.8976 (12.38)    3.4955 (38.01)     43.5985 (12.65)    4.6943 (44.08)         2;0   23.3114 (0.08)         10           1
test_incremental_edit[openai-pyright]     479.8721 (143.33)   485.1784 (131.93)   482.5011 (139.25)   2.1284 (23.14)    482.2121 (139.96)   3.8080 (35.76)         4;0    2.0725 (0.01)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pytest': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers       OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_incremental_edit[pytest-ty]            6.1759 (1.0)        6.5407 (1.0)        6.3590 (1.0)      0.1089 (1.0)        6.3489 (1.0)      0.1481 (1.0)           2;0  157.2562 (1.0)          10           1
test_incremental_edit[pytest-zuban]        25.6445 (4.15)      28.1585 (4.31)      26.0946 (4.10)     0.7413 (6.81)      25.8554 (4.07)     0.2171 (1.47)          1;1   38.3221 (0.24)         10           1
test_incremental_edit[pytest-pyrefly]      43.7380 (7.08)      60.2539 (9.21)      55.0867 (8.66)     5.0871 (46.71)     54.7249 (8.62)     6.6209 (44.71)         2;0   18.1532 (0.12)         10           1
test_incremental_edit[pytest-pyright]     481.6823 (77.99)    496.4127 (75.90)    487.6087 (76.68)    4.4475 (40.84)    487.1871 (76.74)    6.8380 (46.18)         2;0    2.0508 (0.01)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```

### Fetch diagnostics

```shell
----------------------------------------------------------------------------------------- benchmark 'black': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[black-ty]           45.5714 (1.0)       48.4110 (1.0)       46.2253 (1.0)      0.9030 (1.0)       45.7863 (1.0)      0.6442 (1.0)           1;1  21.6332 (1.0)          10           1
test_fetch_diagnostics[black-zuban]        68.0210 (1.49)      72.2958 (1.49)      70.2885 (1.52)     1.3871 (1.54)      70.0759 (1.53)     1.4979 (2.33)          4;0  14.2271 (0.66)         10           1
test_fetch_diagnostics[black-pyrefly]     136.6977 (3.00)     140.0400 (2.89)     137.9579 (2.98)     1.0214 (1.13)     137.8436 (3.01)     1.4433 (2.24)          3;0   7.2486 (0.34)         10           1
test_fetch_diagnostics[black-pyright]     288.8455 (6.34)     295.9460 (6.11)     292.3596 (6.32)     2.1676 (2.40)     291.8834 (6.37)     1.4192 (2.20)          3;3   3.4204 (0.16)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'discord.py': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                                   Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[discord.py-ty]           65.7647 (1.0)       69.4193 (1.0)       67.1087 (1.0)      0.9856 (1.40)      67.1592 (1.0)      0.9663 (2.04)          2;1  14.9012 (1.0)          10           1
test_fetch_diagnostics[discord.py-pyrefly]     146.9131 (2.23)     149.1056 (2.15)     147.7958 (2.20)     0.7045 (1.0)      147.5712 (2.20)     0.4742 (1.0)           3;2   6.7661 (0.45)         10           1
test_fetch_diagnostics[discord.py-zuban]       173.2836 (2.63)     184.4270 (2.66)     178.6940 (2.66)     3.2670 (4.64)     177.8675 (2.65)     4.4270 (9.34)          2;0   5.5962 (0.38)         10           1
test_fetch_diagnostics[discord.py-pyright]     617.0123 (9.38)     633.8816 (9.13)     623.2469 (9.29)     6.0438 (8.58)     621.3358 (9.25)     8.8170 (18.59)         3;0   1.6045 (0.11)         10           1
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------- benchmark 'homeassistant': 4 tests ---------------------------------------------------------------------------------------------
Name (time in ms)                                        Min                   Max                  Mean             StdDev                Median                IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[homeassistant-ty]             73.8848 (1.0)         74.6370 (1.0)         74.2410 (1.0)       0.2154 (1.0)         74.2652 (1.0)       0.3024 (1.0)           2;0  13.4697 (1.0)          10           1
test_fetch_diagnostics[homeassistant-pyrefly]       173.3197 (2.35)       175.0010 (2.34)       174.2619 (2.35)      0.4483 (2.08)       174.3054 (2.35)      0.5055 (1.67)          2;0   5.7385 (0.43)         10           1
test_fetch_diagnostics[homeassistant-zuban]         219.7945 (2.97)       223.1805 (2.99)       221.2369 (2.98)      1.1624 (5.40)       221.2443 (2.98)      1.7266 (5.71)          3;0   4.5200 (0.34)         10           1
test_fetch_diagnostics[homeassistant-pyright]     1,879.6273 (25.44)    1,926.8920 (25.82)    1,901.1551 (25.61)    14.5201 (67.40)    1,900.4183 (25.59)    20.9785 (69.37)         3;0   0.5260 (0.04)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'isort': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[isort-ty]           36.5770 (1.0)       37.2818 (1.0)       36.8039 (1.0)      0.2092 (1.0)       36.7756 (1.0)      0.2680 (1.0)           3;0  27.1710 (1.0)          10           1
test_fetch_diagnostics[isort-zuban]        39.7502 (1.09)      42.1237 (1.13)      40.8914 (1.11)     0.7143 (3.41)      40.8948 (1.11)     0.9715 (3.62)          3;0  24.4550 (0.90)         10           1
test_fetch_diagnostics[isort-pyrefly]      96.4530 (2.64)     111.1118 (2.98)     100.0523 (2.72)     5.4908 (26.25)     97.4178 (2.65)     2.5950 (9.68)          2;2   9.9948 (0.37)         10           1
test_fetch_diagnostics[isort-pyright]     356.7641 (9.75)     359.7698 (9.65)     358.8424 (9.75)     0.9731 (4.65)     359.2523 (9.77)     1.0834 (4.04)          2;1   2.7867 (0.10)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'jinja': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean             StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[jinja-ty]           31.9200 (1.0)       32.3031 (1.0)       32.1454 (1.0)       0.1075 (1.0)       32.1330 (1.0)      0.1225 (1.0)           3;0  31.1087 (1.0)          10           1
test_fetch_diagnostics[jinja-zuban]        82.4432 (2.58)     130.4726 (4.04)      88.7472 (2.76)     14.6912 (136.70)    84.1794 (2.62)     1.2713 (10.38)         1;1  11.2680 (0.36)         10           1
test_fetch_diagnostics[jinja-pyrefly]      90.3372 (2.83)      92.6520 (2.87)      91.4027 (2.84)      0.6617 (6.16)      91.3637 (2.84)     0.8661 (7.07)          3;0  10.9406 (0.35)         10           1
test_fetch_diagnostics[jinja-pyright]     353.1066 (11.06)    357.2978 (11.06)    355.5732 (11.06)     1.6601 (15.45)    355.9968 (11.08)    2.8117 (22.95)         4;0   2.8124 (0.09)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pandas': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers     OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[pandas-ty]          268.9993 (1.0)      270.6188 (1.0)      269.7005 (1.0)      0.4539 (1.0)      269.7233 (1.0)      0.5182 (1.0)           2;0  3.7078 (1.0)          10           1
test_fetch_diagnostics[pandas-pyrefly]     475.3845 (1.77)     481.1376 (1.78)     477.8105 (1.77)     1.7127 (3.77)     477.8802 (1.77)     1.9433 (3.75)          3;0  2.0929 (0.56)         10           1
test_fetch_diagnostics[pandas-pyright]     625.7219 (2.33)     636.8032 (2.35)     630.0429 (2.34)     3.4907 (7.69)     630.0733 (2.34)     5.5673 (10.74)         3;0  1.5872 (0.43)         10           1
test_fetch_diagnostics[pandas-zuban]       655.5762 (2.44)     661.5492 (2.44)     658.2095 (2.44)     2.1585 (4.76)     657.8449 (2.44)     4.4389 (8.57)          4;0  1.5193 (0.41)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

-------------------------------------------------------------------------------------------- benchmark 'prefect': 4 tests --------------------------------------------------------------------------------------------
Name (time in ms)                                  Min                   Max                  Mean            StdDev                Median               IQR            Outliers     OPS            Rounds  Iterations
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[prefect-ty]            123.1759 (1.0)        123.9402 (1.0)        123.5068 (1.0)      0.2111 (1.0)        123.4664 (1.0)      0.2596 (1.0)           2;0  8.0967 (1.0)          10           1
test_fetch_diagnostics[prefect-pyrefly]       419.3184 (3.40)       424.0008 (3.42)       421.5992 (3.41)     1.4931 (7.07)       421.6583 (3.42)     2.2721 (8.75)          5;0  2.3719 (0.29)         10           1
test_fetch_diagnostics[prefect-zuban]         852.0166 (6.92)       865.9340 (6.99)       859.2672 (6.96)     4.1876 (19.83)      859.9102 (6.96)     6.3500 (24.46)         3;0  1.1638 (0.14)         10           1
test_fetch_diagnostics[prefect-pyright]     1,105.0814 (8.97)     1,112.9684 (8.98)     1,108.4856 (8.98)     2.4801 (11.75)    1,108.7286 (8.98)     3.2812 (12.64)         3;0  0.9021 (0.11)         10           1
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------------- benchmark 'pytorch': 4 tests ---------------------------------------------------------------------------------------------
Name (time in ms)                                  Min                   Max                  Mean             StdDev                Median                IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[pytorch-ty]             51.9748 (1.0)         52.6733 (1.0)         52.4564 (1.0)       0.1975 (1.0)         52.5078 (1.0)       0.1465 (1.0)           2;1  19.0635 (1.0)          10           1
test_fetch_diagnostics[pytorch-pyrefly]        82.1603 (1.58)       108.9912 (2.07)        90.2938 (1.72)     11.7192 (59.35)       83.3074 (1.59)     23.5518 (160.76)        3;0  11.0750 (0.58)         10           1
test_fetch_diagnostics[pytorch-pyright]       698.3108 (13.44)      709.9218 (13.48)      701.5171 (13.37)     3.4598 (17.52)      700.3765 (13.34)     3.3173 (22.64)         1;1   1.4255 (0.07)         10           1
test_fetch_diagnostics[pytorch-zuban]       1,852.4960 (35.64)    1,930.4937 (36.65)    1,866.1738 (35.58)    23.2961 (117.98)   1,857.4753 (35.38)     8.3564 (57.04)         1;1   0.5359 (0.03)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'httpx': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[httpx-ty]           33.7670 (1.0)       34.0814 (1.0)       33.9357 (1.0)      0.0879 (1.0)       33.9305 (1.0)      0.0672 (1.0)           3;1  29.4675 (1.0)          10           1
test_fetch_diagnostics[httpx-zuban]        66.4662 (1.97)      70.1549 (2.06)      68.5574 (2.02)     1.2404 (14.11)     68.6791 (2.02)     2.1746 (32.38)         4;0  14.5863 (0.49)         10           1
test_fetch_diagnostics[httpx-pyrefly]      78.8973 (2.34)      79.9715 (2.35)      79.4048 (2.34)     0.3425 (3.90)      79.3542 (2.34)     0.5790 (8.62)          4;0  12.5937 (0.43)         10           1
test_fetch_diagnostics[httpx-pyright]     223.6190 (6.62)     227.1040 (6.66)     224.7162 (6.62)     1.0720 (12.20)    224.3835 (6.61)     1.2620 (18.79)         2;0   4.4501 (0.15)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------------- benchmark 'numpy': 4 tests -----------------------------------------------------------------------------------------------
Name (time in ms)                                 Min                    Max                   Mean             StdDev                 Median                IQR            Outliers     OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[numpy-ty]             126.6198 (1.0)         127.2075 (1.0)         126.9486 (1.0)       0.1944 (1.0)         126.9577 (1.0)       0.3279 (1.0)           4;0  7.8772 (1.0)          10           1
test_fetch_diagnostics[numpy-pyrefly]        307.1317 (2.43)        308.5084 (2.43)        307.8966 (2.43)      0.3710 (1.91)        307.9331 (2.43)      0.4114 (1.25)          2;0  3.2478 (0.41)         10           1
test_fetch_diagnostics[numpy-pyright]      1,188.5540 (9.39)      1,213.2345 (9.54)      1,202.5223 (9.47)      7.1608 (36.84)     1,204.4090 (9.49)      8.1112 (24.74)         3;0  0.8316 (0.11)         10           1
test_fetch_diagnostics[numpy-zuban]       35,993.1815 (284.26)   36,202.8959 (284.60)   36,106.0746 (284.41)   68.0461 (350.09)   36,111.4820 (284.44)   94.9169 (289.45)        4;0  0.0277 (0.00)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'fastapi': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                                Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[fastapi-ty]           74.7487 (1.0)       75.2993 (1.0)       75.0829 (1.0)      0.1740 (1.0)       75.0938 (1.0)      0.1861 (1.0)           4;0  13.3186 (1.0)          10           1
test_fetch_diagnostics[fastapi-pyrefly]     158.9100 (2.13)     159.7424 (2.12)     159.4056 (2.12)     0.3029 (1.74)     159.4718 (2.12)     0.5504 (2.96)          3;0   6.2733 (0.47)         10           1
test_fetch_diagnostics[fastapi-zuban]       163.8802 (2.19)     168.1009 (2.23)     166.3159 (2.22)     1.3287 (7.64)     166.4949 (2.22)     1.7725 (9.53)          4;0   6.0127 (0.45)         10           1
test_fetch_diagnostics[fastapi-pyright]     458.6532 (6.14)     467.4350 (6.21)     462.5065 (6.16)     2.4407 (14.03)    462.4732 (6.16)     2.4978 (13.42)         3;0   2.1621 (0.16)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'sqlalchemy': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                                   Min                 Max                Mean            StdDev              Median               IQR            Outliers     OPS            Rounds  Iterations
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[sqlalchemy-ty]          146.8340 (1.0)      148.3844 (1.0)      147.3727 (1.0)      0.4388 (1.09)     147.3562 (1.0)      0.4533 (1.0)           2;1  6.7855 (1.0)          10           1
test_fetch_diagnostics[sqlalchemy-pyrefly]     207.7005 (1.41)     209.1221 (1.41)     208.4348 (1.41)     0.4029 (1.0)      208.3744 (1.41)     0.4603 (1.02)          3;0  4.7977 (0.71)         10           1
test_fetch_diagnostics[sqlalchemy-pyright]     270.6306 (1.84)     280.5271 (1.89)     273.8540 (1.86)     2.9292 (7.27)     272.9726 (1.85)     2.4118 (5.32)          3;1  3.6516 (0.54)         10           1
test_fetch_diagnostics[sqlalchemy-zuban]       371.3512 (2.53)     376.1529 (2.53)     373.6423 (2.54)     1.5850 (3.93)     374.2392 (2.54)     2.3353 (5.15)          3;0  2.6764 (0.39)         10           1
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'rich': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                             Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[rich-ty]           31.5155 (1.0)       33.0322 (1.0)       31.8266 (1.0)      0.4528 (1.0)       31.6756 (1.0)      0.1172 (1.0)           1;2  31.4202 (1.0)          10           1
test_fetch_diagnostics[rich-pyrefly]      68.0907 (2.16)      79.5571 (2.41)      77.7447 (2.44)     3.4161 (7.54)      78.6515 (2.48)     0.7359 (6.28)          1;1  12.8626 (0.41)         10           1
test_fetch_diagnostics[rich-zuban]        80.0474 (2.54)      82.2218 (2.49)      81.0461 (2.55)     0.7444 (1.64)      80.9664 (2.56)     1.3041 (11.13)         5;0  12.3387 (0.39)         10           1
test_fetch_diagnostics[rich-pyright]     309.1311 (9.81)     317.4539 (9.61)     311.5068 (9.79)     2.9620 (6.54)     309.9449 (9.78)     2.4120 (20.59)         2;2   3.2102 (0.10)         10           1
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'django': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[django-ty]           18.4864 (1.0)       19.6935 (1.0)       18.8871 (1.0)      0.4017 (1.0)       18.6932 (1.0)      0.2876 (1.0)           2;2  52.9461 (1.0)          10           1
test_fetch_diagnostics[django-zuban]        44.9221 (2.43)      48.5612 (2.47)      46.7636 (2.48)     1.1963 (2.98)      46.8000 (2.50)     2.0443 (7.11)          3;0  21.3842 (0.40)         10           1
test_fetch_diagnostics[django-pyrefly]      55.0694 (2.98)      61.2971 (3.11)      57.7769 (3.06)     2.3423 (5.83)      56.5926 (3.03)     4.0705 (14.15)         3;0  17.3080 (0.33)         10           1
test_fetch_diagnostics[django-pyright]     585.8623 (31.69)    598.7590 (30.40)    590.0158 (31.24)    3.7390 (9.31)     589.1459 (31.52)    3.0687 (10.67)         2;1   1.6949 (0.03)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'sympy': 4 tests ----------------------------------------------------------------------------------------
Name (time in ms)                              Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[sympy-ty]           56.4135 (1.0)       57.0546 (1.0)       56.7397 (1.0)      0.2044 (1.0)       56.7220 (1.0)      0.2029 (1.0)           4;0  17.6243 (1.0)          10           1
test_fetch_diagnostics[sympy-pyrefly]     143.7908 (2.55)     146.6585 (2.57)     145.5058 (2.56)     0.8063 (3.94)     145.4624 (2.56)     0.8567 (4.22)          3;1   6.8726 (0.39)         10           1
test_fetch_diagnostics[sympy-zuban]       253.8607 (4.50)     260.1072 (4.56)     256.3991 (4.52)     1.8660 (9.13)     256.3253 (4.52)     2.6212 (12.92)         3;0   3.9002 (0.22)         10           1
test_fetch_diagnostics[sympy-pyright]     390.7347 (6.93)     395.7479 (6.94)     393.7545 (6.94)     1.8546 (9.07)     393.9574 (6.95)     3.0748 (15.15)         3;0   2.5397 (0.14)         10           1
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

----------------------------------------------------------------------------------------- benchmark 'openai': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median                IQR            Outliers      OPS            Rounds  Iterations
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[openai-ty]           52.1178 (1.0)       53.0530 (1.0)       52.6207 (1.0)      0.2374 (1.0)       52.6451 (1.0)       0.1857 (1.0)           2;2  19.0039 (1.0)          10           1
test_fetch_diagnostics[openai-pyrefly]     105.3658 (2.02)     127.1120 (2.40)     113.0158 (2.15)     9.3118 (39.22)    106.3613 (2.02)     16.9484 (91.24)         3;0   8.8483 (0.47)         10           1
test_fetch_diagnostics[openai-zuban]       135.6065 (2.60)     138.5743 (2.61)     136.9398 (2.60)     0.9952 (4.19)     137.1053 (2.60)      1.6694 (8.99)          5;0   7.3025 (0.38)         10           1
test_fetch_diagnostics[openai-pyright]     513.0305 (9.84)     531.0344 (10.01)    521.1435 (9.90)     5.4671 (23.03)    519.6677 (9.87)      8.6628 (46.64)         3;0   1.9189 (0.10)         10           1
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

---------------------------------------------------------------------------------------- benchmark 'pytest': 4 tests -----------------------------------------------------------------------------------------
Name (time in ms)                               Min                 Max                Mean            StdDev              Median               IQR            Outliers      OPS            Rounds  Iterations
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
test_fetch_diagnostics[pytest-ty]           56.8538 (1.0)       57.4518 (1.0)       57.1791 (1.0)      0.1845 (1.0)       57.1667 (1.0)      0.2357 (1.0)           3;0  17.4889 (1.0)          10           1
test_fetch_diagnostics[pytest-zuban]       131.2900 (2.31)     135.2962 (2.35)     133.2494 (2.33)     1.3924 (7.55)     133.1713 (2.33)     2.5184 (10.69)         4;0   7.5047 (0.43)         10           1
test_fetch_diagnostics[pytest-pyrefly]     153.8045 (2.71)     166.3967 (2.90)     156.2515 (2.73)     3.7126 (20.12)    155.3930 (2.72)     2.6080 (11.07)         1;1   6.3999 (0.37)         10           1
test_fetch_diagnostics[pytest-pyright]     288.4644 (5.07)     292.3827 (5.09)     290.3036 (5.08)     1.2204 (6.61)     290.1996 (5.08)     1.7481 (7.42)          3;0   3.4447 (0.20)         10           1
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
```
