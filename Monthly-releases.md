### Releases

Logged-in as the `pbuild` user:

```sh
DATE=$(cat /var/pomcur/sources/current_pombase_database_date.txt)
echo releasing: $DATE
sleep 5
/var/pomcur/scripts/monthly-release $DATE
(cd ~/git/pombase-scripts/
 git pull
 ./make-public-release $DATE ~/git/pombase-scripts/release_readme_files)
rsync --delete-during -avHSP /var/www/pombase/monthly_releases/2025/ babraham-pombase:/var/www/html/monthly_releases/2025/
```

The [monthly-release script](https://github.com/pombase/pombase-scripts/blob/main/monthly-release) is under version control in the [pombase-scripts repo](https://github.com/pombase/pombase-scripts/)

