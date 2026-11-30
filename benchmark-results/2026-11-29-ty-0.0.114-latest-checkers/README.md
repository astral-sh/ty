# ty 0.0.114 benchmark evidence

This archive contains fresh CLI and LSP results for ty 0.0.114 and the checker versions listed in the manifest. CLI JSON files preserve the original Hyperfine exports, including all 1,400 samples. LSP JSON files preserve every pytest-benchmark timing object and test outcome. The command index records the checksums of the original pytest exports. Machine identifiers and exception tracebacks were omitted from the LSP exports.

The CLI run recorded 89 timings and one preflight timeout for Zuban on NumPy. The LSP run recorded 133 benchmarks and three Zuban edit failures on discord.py, NumPy, and PyTorch. Mypy participates in the CLI suite.

The manifest records versions, settings, and checksums. The command index links each result to its command and protocol record. Project revisions, CLI root lists, dependency freezes, and generated configs are included under `inputs/`. Commands use the original temporary fixture paths and can be replayed by pointing them at matching checkouts and installed executables.
