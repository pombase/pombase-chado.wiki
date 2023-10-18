### Releases

Logged-in as `pbuild`:

```sh
/var/pomcur/scripts/monthly-release 2021-11-03
```

Replace `2021-11-03` we the release date of a working nightly load from the start of the month, preferably from the 1st.

Select a date from the file names in the [nightly load directly](https://curation.pombase.org/dumps/builds/).

Or:

```sh
DATE=$(cat /var/pomcur/sources/current_pombase_database_date.txt); echo releasing: $DATE; sleep 20; /var/pomcur/scripts/monthly-release $DATE
```

The [monthly-release script](https://github.com/pombase/pombase-scripts/blob/main/monthly-release) is under version control in the [pombase-scripts repo](https://github.com/pombase/pombase-scripts/)