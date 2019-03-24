The app is deployed on Heroku with staging and production servers.  Everyone with commit privileges to this repo, should be able to push to staging, since we should update staging whenever we update the code.  If you don't have access and you are ready to accept a pull request, ask a [project admin](Project-Admins).

Here's a sample .git/config:

```
   [remote "heroku"]
	url = git@heroku.com:bridgetroll.git
	fetch = +refs/heads/*:refs/remotes/heroku/*
   [remote "staging"]
	url = git@heroku.com:bridgetroll-staging.git
	fetch = +refs/heads/*:refs/remotes/heroku/*
```

then to deploy the app to staging:

```
git push staging master
```

to production:

```
git push heroku master
```

publish new course descriptions
```
heroku run rake populate_courses --remote staging
```


## staging environment
staging is setup just like production, except
```
heroku config:set RACK_ENV=staging RAILS_ENV=staging --remote staging
```

### resetting the database

#### (1) set up db locally
```
export FORCE_POSTGRES=1
bundle
db:setup
```

#### (2) reset staging db

To execute database commands on heroku, we need the named database URL found via `heroku pg:info` (which isn't a URL at all, but rather a reference like `HEROKU_POSTGRESQL_BLUE_URL`. The commands below capture it into a variable, then reset the database

```
STAGING_DB_URL=`heroku pg:info --remote staging | sed -n "s/^=== \(.*\)$/\1/p"`
echo $STAGING_DB_URL 
heroku pg:reset $STAGING_DB_URL --remote staging
```

then you will need to confirm that you really want to reset the database


#### (3) push local db to heroku staging

```
heroku pg:push bridgetroll_development $STAGING_DB_URL --remote staging
```





