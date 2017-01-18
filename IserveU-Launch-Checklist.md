# IserveU Launch Checklist
This is a checklist of things to check and do before launching a version of IserveU.


***
## Email
* upload the email csv to `storage/app/`.
* rename it to `nationbuilder.csv`.
* set email in `.env` to mailtrap.
* run `$ php artisan migrate:csv`.
* verify that the email text looks good in mailtrap.
* click `Get Started` and set your password.