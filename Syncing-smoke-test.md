## Cheta (Ska eng archive) telemetry syncing smoke test

This shows steps to demonstrate the installation and basic functionality of
maintaining a copy of the cheta archive using the new sync infrastructure.

The steps are written for Mac/linux, and probably need some translation
into Window-ese.

This was done using [8e2fc909](https://github.com/sot/eng_archive/tree/8e2fc909970898df869f7963f8261df5f18635cd).

### Install

In your usual platform-dependent fashion, install the `sync` branch of
the `eng_archive` repo to a local dev installation of Ska3.

The `sync` branch is based off of `master` which includes the merged [cheta #159](https://github.com/sot/eng_archive/pull/159) PR that does a dual-install to both 
`Ska.engarchive` and `cheta`.  I tested this on my Windows 10, fingers crossed
it works on the FOT laptops.

NOTE: this branch is currently installed on ska3-test on HEAD linux (`/proj/sot/ska3/test`).

### Get a micro-version of the full archive for testing

This includes only a few MSIDs from the `acis4eng` content type.

```
(ska3-test) neptune$ cd tmp  # or wherever
(ska3-test) neptune$ mkdir test_sync
(ska3-test) neptune$ cd test_sync

<HOST> below can be either `chimchim` or `kadi` or `ccosmos`.

(ska3-test) neptune$ rsync -av <HOST>:/proj/sot/ska/data/cheta/test_sync/ ./
aldcroft@kadi.cfa.harvard.edu's password:
receiving file list ... done
./
data/
data/acis4eng/
data/acis4eng/1PIN1AT.h5
data/acis4eng/1WRAT.h5
data/acis4eng/1WRBT.h5
data/acis4eng/TIME.h5
data/acis4eng/archfiles.db3
data/acis4eng/colnames.pickle
data/acis4eng/5min/
data/acis4eng/5min/1PIN1AT.h5
data/acis4eng/5min/1WRAT.h5
data/acis4eng/5min/1WRBT.h5
data/acis4eng/daily/
data/acis4eng/daily/1PIN1AT.h5
data/acis4eng/daily/1WRAT.h5
data/acis4eng/daily/1WRBT.h5

sent 314 bytes  received 68878288 bytes  3935920.11 bytes/sec
total size is 68868941  speedup is 1.00
```
### Set up environment variable telling cheta where local archive lives

Normally `cheta` / `Ska.engarchive` looks in `$SKA/data/eng_archive` for data,
but we set an environment variable to point it elsewhere.
```
(ska3-test) neptune$ pwd
/Users/aldcroft/tmp/test_sync

(ska3-test) neptune$ export ENG_ARCHIVE=$PWD
```

### Check that this worked and date range matches expectation

Also check that `cheta` and `Ska.engarchive` both import OK and have the
right version.

```
(ska3-test) neptune$ ipython --matplotlib
Python 3.6.2 |Continuum Analytics, Inc.| (default, Jul 20 2017, 13:14:59)
Type 'copyright', 'credits' or 'license' for more information
IPython 6.1.0 -- An enhanced Interactive Python. Type '?' for help.
Using matplotlib backend: MacOSX

In [1]: import Ska.engarchive

In [2]: Ska.engarchive.__version__
Out[2]: '4.45'

In [3]: import cheta

In [4]: cheta.__version__
Out[4]: '4.45'

In [5]: from Ska.engarchive import fetch
fetch: using ENG_ARCHIVE=/Users/aldcroft/tmp/test_sync for archive path

In [6]: fetch.get_time_range('1wrat', format='fits')
Out[6]: ('1999-12-31T22:41:37.260', '2019-07-10T01:08:20.170')

In [7]: dat = fetch.Msid('1wrat', '2019-07-08')

In [8]: dat.plot()

In [9]: dat = fetch.Msid('1wrat', '2019-07-08', stat='5min')

In [10]: dat = fetch.Msid('1wrat', '2019-07-08', stat='daily')
```

### Now update the archive by a couple of days through 2019-07-12

You need to be on the OCC or SI VPN to see `icxc`.  The code can also do the update using a
sync repository on local disk, but in practice this is mostly just for testing.

For stats data (5min, daily), for the first update it digs back a little in time to make
sure it has overlap.  Later once it knows (and remembers) which sync files it has applied
then it only downloads what is necessary.

The `--date-stop` argument is just for testing, in practice one would almost always
not supply this, in which case it applies all available sync data to bring the local
archive up to date.

```
(ska3-test) neptune$ python -m cheta.update_client_archive --date-stop 2019-07-12 --log-level=20

fetch: using ENG_ARCHIVE=/Users/aldcroft/tmp/test_sync for archive path
2019-07-26 10:58:16,628 
2019-07-26 10:58:16,628 Processing full data for acis4eng
2019-07-26 10:58:16,741 Reading index file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/index.ecsv
2019-07-26 10:58:17,087 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-09T0331z/full.pkl.gz
2019-07-26 10:58:17,268 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-11T0208z/full.pkl.gz
2019-07-26 10:58:17,509 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-12T0548z/full.pkl.gz
2019-07-26 10:58:17,580 
2019-07-26 10:58:17,580 Processing 5min data for acis4eng
2019-07-26 10:58:17,669 Reading index file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/index.ecsv
2019-07-26 10:58:17,868 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-08T0051z/5min.pkl.gz
2019-07-26 10:58:18,036 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-08T1150z/5min.pkl.gz
2019-07-26 10:58:18,156 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-09T0331z/5min.pkl.gz
2019-07-26 10:58:18,297 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-11T0208z/5min.pkl.gz
2019-07-26 10:58:18,429 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-12T0548z/5min.pkl.gz
2019-07-26 10:58:18,479 
2019-07-26 10:58:18,479 Processing daily data for acis4eng
2019-07-26 10:58:18,565 Reading index file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/index.ecsv
2019-07-26 10:58:18,778 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-03T2038z/daily.pkl.gz
2019-07-26 10:58:18,935 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-04T1812z/daily.pkl.gz
2019-07-26 10:58:19,090 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-08T0051z/daily.pkl.gz
2019-07-26 10:58:19,231 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-08T1150z/daily.pkl.gz
2019-07-26 10:58:19,407 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-09T0331z/daily.pkl.gz
2019-07-26 10:58:19,577 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-11T0208z/daily.pkl.gz
2019-07-26 10:58:19,819 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-12T0548z/daily.pkl.gz
```

### Now check that it got data

```
(ska3-test) neptune$ ipython --matplotlib
Python 3.6.2 |Continuum Analytics, Inc.| (default, Jul 20 2017, 13:14:59) 
Type 'copyright', 'credits' or 'license' for more information
IPython 6.1.0 -- An enhanced Interactive Python. Type '?' for help.
Using matplotlib backend: MacOSX

In [1]: from cheta import fetch
fetch: using ENG_ARCHIVE=/Users/aldcroft/tmp/test_sync for archive path

In [2]: fetch.get_time_range('1wrat', format='fits')
Out[2]: ('1999-12-31T22:41:37.260', '2019-07-13T11:59:43.388')

In [3]: dat = fetch.Msid('1wrat', '2019-07-08')

In [4]: dat.plot()
```

### Update again through 2019-07-14

This time it only downloads the required data.  (The fact that it reads the same index file 3 times will be fixed).

```
(ska3-test) neptune$ python -m cheta.update_client_archive --date-stop 2019-07-14 --log-level=20
fetch: using ENG_ARCHIVE=/Users/aldcroft/tmp/test_sync for archive path
2019-07-26 11:01:17,931 
2019-07-26 11:01:17,931 Processing full data for acis4eng
2019-07-26 11:01:18,044 Reading index file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/index.ecsv
2019-07-26 11:01:18,425 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-13T1754z/full.pkl.gz
2019-07-26 11:01:18,493 
2019-07-26 11:01:18,493 Processing 5min data for acis4eng
2019-07-26 11:01:18,578 Reading index file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/index.ecsv
2019-07-26 11:01:18,694 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-13T1754z/5min.pkl.gz
2019-07-26 11:01:18,734 
2019-07-26 11:01:18,734 Processing daily data for acis4eng
2019-07-26 11:01:18,812 Reading index file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/index.ecsv
2019-07-26 11:01:18,937 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-13T1754z/daily.pkl.gz
```

### Bring local archive up to date

This is the normal calling pattern (except that in the final release there will be a
script `cheta_update_client_archive` that is installed in the path with `python` or `ipython`).

NOTE: there is a bug in the way the sync data are written out for daily stats, probably some off-by-one.
The good news is that the code which applies the sync data is careful to check integrity and
crash out in case of a problem.  Users should never see this, but the archive won't get corrupted
if they do.

```
(ska3-test) neptune$ python -m cheta.update_client_archive --log-level=20
fetch: using ENG_ARCHIVE=/Users/aldcroft/tmp/test_sync for archive path
2019-07-26 11:01:53,358 
2019-07-26 11:01:53,358 Processing full data for acis4eng
2019-07-26 11:01:53,464 Reading index file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/index.ecsv
2019-07-26 11:01:53,878 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-15T0442z/full.pkl.gz
2019-07-26 11:01:54,112 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-16T2335z/full.pkl.gz
2019-07-26 11:01:54,379 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-18T0503z/full.pkl.gz
2019-07-26 11:01:54,646 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-19T1319z/full.pkl.gz
2019-07-26 11:01:54,893 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-21T0005z/full.pkl.gz
2019-07-26 11:01:55,119 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-22T0533z/full.pkl.gz
2019-07-26 11:01:55,338 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-24T0343z/full.pkl.gz
2019-07-26 11:01:55,571 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-25T0726z/full.pkl.gz
2019-07-26 11:01:55,630 
2019-07-26 11:01:55,630 Processing 5min data for acis4eng
2019-07-26 11:01:55,714 Reading index file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/index.ecsv
2019-07-26 11:01:55,821 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-15T0442z/5min.pkl.gz
2019-07-26 11:01:55,998 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-16T2335z/5min.pkl.gz
2019-07-26 11:01:56,140 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-18T0503z/5min.pkl.gz
2019-07-26 11:01:56,306 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-19T1319z/5min.pkl.gz
2019-07-26 11:01:56,440 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-21T0005z/5min.pkl.gz
2019-07-26 11:01:56,575 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-22T0533z/5min.pkl.gz
2019-07-26 11:01:56,727 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-24T0343z/5min.pkl.gz
2019-07-26 11:01:56,875 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-25T0726z/5min.pkl.gz
2019-07-26 11:01:56,916 
2019-07-26 11:01:56,916 Processing daily data for acis4eng
2019-07-26 11:01:57,005 Reading index file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/index.ecsv
2019-07-26 11:01:57,124 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-15T0442z/daily.pkl.gz
2019-07-26 11:01:57,299 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-16T2335z/daily.pkl.gz
2019-07-26 11:01:57,494 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-18T0503z/daily.pkl.gz
2019-07-26 11:01:57,595 Reading update date file https://icxc.cfa.harvard.edu/aspect/cheta/sync/acis4eng/2019-07-19T1319z/daily.pkl.gz
Traceback (most recent call last):
  File "/Users/aldcroft/miniconda3/envs/ska3-test/lib/python3.6/runpy.py", line 193, in _run_module_as_main
    "__main__", mod_spec)
  File "/Users/aldcroft/miniconda3/envs/ska3-test/lib/python3.6/runpy.py", line 85, in _run_code
    exec(code, run_globals)
  File "/Users/aldcroft/miniconda3/envs/ska3-test/lib/python3.6/site-packages/cheta/update_client_archive.py", line 422, in <module>
    main()
  File "/Users/aldcroft/miniconda3/envs/ska3-test/lib/python3.6/site-packages/cheta/update_client_archive.py", line 418, in main
    sync_stat_archive(opt, sync_files, fetch.msid_files, logger, content, stat)
  File "/Users/aldcroft/miniconda3/envs/ska3-test/lib/python3.6/site-packages/cheta/update_client_archive.py", line 274, in sync_stat_archive
    append_stat_col(dat, stat_file, msid, date_id, opt, logger)
  File "/Users/aldcroft/miniconda3/envs/ska3-test/lib/python3.6/site-packages/cheta/update_client_archive.py", line 316, in append_stat_col
    raise ValueError(f'ERROR: unexpected discontinuity '
ValueError: ERROR: unexpected discontinuity row0 7139 != len 7138
```
