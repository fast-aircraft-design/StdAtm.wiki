The project uses [pytest-benchmark](https://pypi.org/project/pytest-benchmark/) to monitor the evolution of CPU performances of the framework.

To assess non-regression, unit tests can be launched in a classical way from project root folder using 
```bash
pytest
```
(use option `--cov` to activate code coverage analysis)

To assess CPU performances, unit tests can be launched from project root folder using 
```bash
pytest --benchmark-enable
```
Therefore, the `test_performances_*()` tests will be run several times by pytest-benchmark. Benchmark results will be stored in `.benchmarks/` folder.

The synthesis of these results can be shown using
```bash
pytest-benchmark compare --group-by name --sort mean
```
Tests will be listed along with their numeral order and the associated commit hash.

When developing a new feature, the good practice is to run the benchmark before any modification. Twice is better to account for uncertainties (current benchmark settings in `pyproject.toml` aim at a total execution time around 1 minute, but better accuracy could be achieved by allowing longer runs with `--benchmark-max-time=10.0` or more).

Once the baseline is set, the benchmark can be run each time needed to see the effect of operated modifications.
