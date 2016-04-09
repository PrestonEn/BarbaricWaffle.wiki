# Emails with Laravel 5.2

### [Laravel 5.2 mail docs](https://laravel.com/docs/master/mail)

All developers should use the same email and set up 2 step authentication to allow their machine to send emails.
A solution may need to be developed to allow this in production.

To sign into the account from gmail:
* email: homestead.proto@gmail.com
* passw: homestead4F00

your .env file MAIL variables should be modified as follows:

MAIL_DRIVER=smtp

MAIL_HOST=smtp.gmail.com

MAIL_PORT=587

MAIL_USERNAME=homestead.proto@gmail.com

MAIL_PASSWORD=xzdmobpusrclcqit 

MAIL_ENCRYPTION=tls



