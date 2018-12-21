You have the choice between 3 mailers. Well really it's 2, because the file driver does not actually send anything.

### File

This driver will simply output whatever parameters you pass to it, to a file in the path specified in the .env `process.env.MAIL_FILE_PATH`.

### Sendgrid

This driver is really just a wrapper for [@sendgrid/mail](https://www.npmjs.com/package/@sendgrid/mail).

### SMTP

This driver will use your specified SMTP server to send emails. It also, is merely a wrapper for [nodemailer](https://www.npmjs.com/package/nodemailer)