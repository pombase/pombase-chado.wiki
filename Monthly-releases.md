### Releases

Logged-in as the `pbuild` user:

```sh
DATE=$(cat /var/pomcur/sources/current_pombase_database_date.txt)
# or:
DATE=2026-02-01
echo releasing: $DATE
sleep 5
/var/pomcur/scripts/monthly-release $DATE
(cd ~/git/pombase-scripts/
 git pull
 ./make-public-release $DATE ~/git/pombase-scripts/release_readme_files)
rsync -c --delete-during -avHSP /var/www/pombase/monthly_releases/2026/ babraham-pombase:/var/www/html/monthly_releases/2026/
```

The `monthly-release` and `make-public-release` scripts are in the [pombase-scripts repo](https://github.com/pombase/pombase-scripts/)

Update latest release redirect:
```
vi /etc/httpd/conf.d/333-pombase-latest-release.conf`
systemctl reload httpd
```
