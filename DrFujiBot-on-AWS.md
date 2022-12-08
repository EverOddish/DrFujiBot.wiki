## Elastic Beanstalk

1. Edit `~/.aws/credentials` to add access key in new profile named `pchal`
1. `cd DrFujiBot_Django`
1. `eb init --profile pchal`
1. Open `DrFujiBot_Django/settings.py` and verify that `local` is set to `False`
1. Edit `.ebextensions/db-migrate.config` to uncomment the `02_createsuperuser` block
1. `eb create drfujibot-env` (creates environment and uploads source)
1. Edit `DrFujiBot_Django/settings.py` to add the environment URL to `ALLOWED_HOSTS`
1. In the AWS Console, open the new environment, click "Configuration", then find "Database" and click "Edit"

 - Engine: postgres
 - Engine version: 14.5
 - Instance class: db.t4g.micro
 - Storage: 5 (GB)
 - Availability: Low (one AZ)
 - Database retention policy: Retain

1. Run `eb deploy` with updated `ALLOWED_HOSTS`