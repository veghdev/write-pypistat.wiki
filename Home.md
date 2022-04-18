# Tutorial

write-pypistat makes it easy to collect, filter and save pypi statistics to csv files.

## Initilaize a new WritePypiStat class

`WritePypiStat`'s constructor has two parameter:
* `package` : `str` \
name of the target pypi package
* `outdir` : `str`, optional \
path of the directory where the gathered data will be saved into csv files (default None)

In these examples we initilaize a `WritePypiStat` class in order to collect statistics about `write-pypistat` pypi package.

#### Example - Initilaize without `outdir`

Because `outdir` is `None` the gathered statistics will be only printed to the console.

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("write-pypistat")
```

#### Example - Initilaize with `outdir`

Because `outdir` is not `None` the gathered statistics will be saved into csv files too.

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("write-pypistat", "stats/write-pypistat")
```

## Properties of the WritePypiStat class

`WritePypiStat` has three property:
* `outdir` : `str`, optional \
path of the directory where the gathered data will be saved into csv files (default None)
* `drop_percent_column` : `bool`, optional \
flag used to drop percent column (derived) from pypi statistics (default `True`)
* `drop_total_row` : `bool`, optional \
flag used to drop total row (derived) from pypi statistics (default `True`)

#### Example - Change `outdir`

`outdir` can be changed or set at anytime.

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("write-pypistat")

write_pypistat.outdir = "stats/write-pypistat"
```

#### Example - Change `drop_percent_column`

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("write-pypistat")

write_pypistat.drop_percent_column= False
```

#### Example - Change `drop_total_row`

```python
from writepypistat import WritePypiStat

write_pypistat = WritePypiStat("write-pypistat")

write_pypistat.drop_total_row= False
```