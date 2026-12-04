# Homework task from 04.12.26

## Description
Please create a docker compose file that runs nextcloud using mariadb and redis.

You can find a good starting point here:

https://hub.docker.com/_/nextcloud/#auto-configuration-via-environment-variables

Disclaimer: There are already a lot of finished docker compose files for exactly this case.
You can of course copy their solutions - but you wont learn much. Is that the kind of person you want to be?

## What is Nextcloud?
Think google apps (docs, spreadsheets, mail, photos...) but hosted by you.


# Bonus challenge
Create a dockerfile that takes any html/js/css content and packages it together with nginx
When the container starts and the user browses to whatever port nginx is listening on, the browser should display the html/js/css content.

If you cant think of any project to use, this might be a decent option: https://github.com/gabrielecirulli/2048
but if you have something that might need intermediate steps like npm ci, npm build (...) that would be even better