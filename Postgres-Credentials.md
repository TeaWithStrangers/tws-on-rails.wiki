**WARNING**: All credentials have full R/W access to all tables in the DB; Heroku does not provide for having read-only credentials. Do **not** issue any statements to the DB with `INSERT` or `UPDATE` statements.

* To Fetch
    * `heroku pg:credentials HEROKU_POSTGRESQL_PURPLE_URL -a tws-prod`

* To Reset (do so whenever someone leaves the team):
    * `heroku pg:credentials --reset -a tws-prod`