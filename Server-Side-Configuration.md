These settings are changed in the .env file in the site root. You can also change settings in the config/ file.

```
APP_ENV=local
APP_DEBUG=true
APP_BOUNCER=true  // Rejects API input
APP_KEY="run 'php artisan key:generate' to set this"
APP_NAME="IserveU Deployment"
APP_LIVERELOAD=false

DEBUGBAR_ENABLED=true //Shows a PHP debug bar at the bottom of the page

DB_HOST=localhost
DB_DATABASE=iserveu
DB_USERNAME=iserveu
DB_PASSWORD=iserveu

CACHE_DRIVER=array
SESSION_DRIVER=file
QUEUE_DRIVER=sync
QUEUE_NAME=isu
CACHE_PREFIX=isu

MAIL_DRIVER=smtp
MAIL_HOST=mailtrap.io
MAIL_PORT=25
MAIL_USERNAME=username
MAIL_PASSWORD=password
MAIL_FROM_ADDRESS=no.reply@address.ca
MAIL_FROM_NAME="My IserveU Install"

TIMEZONE=America/Yellowknife // We know our roots
URL=http://localhost

SENTRY_DSN=https://XXXXXXXXXXXXXXXXXX:XXXXXXXXXXXXXXXXXX@sentry.io/160800 // Sentry can be used to monitor your install
SENTRY_PUBLIC_DSN=https://XXXXXXXXXXXXXXXXXX@sentry.io/160800

```