# IserveU Launch Checklist
This is a checklist of things to check and do before launching a version of IserveU.

***
## Email Tests
* Check creating a user and receiving an email
* Check resetting a password
* Check default preferences

***
## Welcome Emails
* upload the email csv to `storage/app/`.
* rename it to `nationbuilder.csv`.
* run `$ php artisan migrate:csv`.
* verify that the email text looks good in mailtrap.
* click `Get Started` and set your password.
* Done! 