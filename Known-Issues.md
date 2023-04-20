## Issue #1: I couldn't get the db to seed on Heroku

I was thinking I would be able to seed the db on Heroku with:
```
heroku run bin/rails db:seed -a affyex-quote-editor
```

This worked to get data into Heroku DB:
```
$ heroku pg:reset -a affyex-quote-editor
$ heroku pg:push quote_editor_development postgresql-convex-48779 -a affyex-quote-editor
```
