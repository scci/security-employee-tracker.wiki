1. From SSH, clone the application into your web root directory. 
`git clone https://github.com/scci/security-employee-tracker.git`
2. Set your domain to point to the _security-employee-tracker/public_ directory.
3. From SSH, execute `composer install` from within the _security-employee-tracker_ directory.
4. Navigate to your site/install. IE: http://set.company.com/install or http://localhost/security-employee-tracker/public/install
  1. Follow the on screen prompts. 
  2. Update your .env file as needed.
  3. Check for required extensions and permissions.
  4. Perform the database installation (this may take some time).
  5. Create Admin User.
  6. Note: Install page will only be available upon initialization.
6. Create a cron job/scheduled task: `* * * * * php /path/to/artisan schedule:run >> /dev/null 2>&1` (artisan is located in the application root directory.)
7. From SSH, execute `php artisan generate:key` to have one unique to you (heightened security).

## Updating

* Execute `git pull`.
* If there was a database update/new migration files, execute `php artisan migrate --force`