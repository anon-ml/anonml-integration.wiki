# Description
Purpose of this service is to apply regular expressions to the input to find parts to anonymize.
There are build-in rules for birthdates, IP, IBAN, licence plates, e-mails and client numbers. User can en/disable, change and create rules.

# Installation
Before installing the rule based service, `core` and `document management` need to be installed.
After that `mvn clean install` is enough.

# API
The rule based service is accessable under `http://localhost:9002`