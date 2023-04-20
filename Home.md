# Turbo Rails Tutorial
https://www.hotrails.dev/turbo-rails

Learn how to leverage the power of the turbo-rails library now included by default in Rails 7 to write reactive single-page applications without having to write a single line of custom JavaScript.

Running on Heroku: https://affyex-quote-editor.herokuapp.com/

User accounts for testing (password is password):<br>
accountant: accountant@kpmg.com<br>
manager: manager@kpmg.com<br>
eavesdropper: eavesdropper@pwc.com<br>

**You only see the Quotes and the Line Items from people within your company.**


Someone else's working codebase for reference: https://github.com/yersel500/quote_editor

---

### This needs Redis:<br>
The following gets you the heroku-redis:mini add-on - other packages are available if necessary.
```
heroku addons:create heroku-redis:mini -a affyex-quote-editor
```

---

### This worked to get data into Heroku DB:
This is pushing what I had in my local db:quote_editor_development to the db on heroku:postgresql-convex-48779 for the app:affyex-quote-editor 
```
heroku pg:push quote_editor_development postgresql-convex-48779 -a affyex-quote-editor
```
### I named this with the prefix 'affyex' as in 'Affygility Example'.

