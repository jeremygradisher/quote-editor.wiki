## Set-up from scratch.

1. Clone the repository: https://github.com/jeremygradisher/quote-editor.git
```
git clone https://github.com/jeremygradisher/quote-editor.git
```

2. Change Ruby version if need be:
```
ruby "3.1.4"
```
https://github.com/jeremygradisher/resources#installing-ruby-versions-with-rbenv


3. bundle install
```
bundle install
```

4. Type the bin/setup command to install the dependencies and create the database:
```
bin/setup
```

5. Precompile javascript/css:
```
rails assets:precompile
```

6. We can now run the rails server, and the scripts that precompile the CSS and the JavaScript code with the bin/dev command:
```
bin/dev
```

7. We can now go to ```http://localhost:3000```, and we should see the Rails boot screen.