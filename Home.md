# Tutorial

write-pypistat makes it easy to collect, filter and save pypi statistics to csv files.

Visit our [documentation](https://veghdev.github.io/write-pypistat/) site for code reference.

## Initilaize a new WritePypiStat class

In these examples we initilaize a `WritePypiStat` class in order to collect statistics about `pypistats` pypi package.

#### Example - Initilaize without `outdir`

Because `outdir` is `None` the gathered statistics will be only printed to the console.

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("pypistats")
```

#### Example - Initilaize with `outdir`

Because `outdir` is not `None` the gathered statistics will be saved into csv files too.

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("pypistats", "stats/pypistat")
```

## Properties of the WritePypiStat class

#### Example - Change `outdir`

`outdir` can be changed or set at anytime.

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("pypistats")

write_pypistat.outdir = "stats/pypistat"
```

#### Example - Change `date_period`

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("pypistats")

write_pypistat.date_period= "month"
```

#### Example - Change `write_package_name`

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("pypistats")

write_pypistat.write_package_name = True
```

#### Example - Change `merge_stored_data`

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("pypistats")

write_pypistat.merge_stored_data = False
```

#### Example - Change `drop_percent_column`

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("pypistats")

write_pypistat.drop_percent_column= False
```

#### Example - Change `drop_total_row`

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("pypistats")

write_pypistat.drop_total_row= False
```

## Methods of the WritePypiStat class

### `get_pypistat`

#### Example - Get pypi `overall` statistics between `2022-03-01` and `2022-04-10`

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("pypistats")

stats = write_pypistat.get_pypistat("overall", "2022-03", "2022-04-10")
```

### `write_pypistat`

#### Example - Write pypi `system` statistics between `2022-01-01` and `2022-03-31`, grouped by month

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("pypistats")
write_pypistat.date_period = "month"

write_pypistat.write_pypistat("system", "2022", "2022-03")
```