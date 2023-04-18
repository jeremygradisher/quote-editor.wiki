## Organizing CSS files in Ruby on Rails

https://www.hotrails.dev/turbo-rails/css-ruby-on-rails

Organizing CSS files in Ruby on Rails
In this chapter, we will write some CSS using the BEM methodology to create a nice design system for our application.

32. Added a bunch of sass/css: <br>
The mixins folder - app/assets/stylesheets/mixins/_media.scss<br>
The configuration folder - app/assets/stylesheets/config/_variables.scss<br>
Global styles - app/assets/stylesheets/config/_reset.scss<br>
The components folder - app/assets/stylesheets/components/ - _btn and _quote<br>
.form component - app/assets/stylesheets/components/_form.scss<br>
.visually-hidden component - app/assets/stylesheets/components/_visually_hidden.scss<br>
Error messages: app/assets/stylesheets/components/_error_message.scss<br>
Layouts folder container - app/assets/stylesheets/layouts/_container.scss

Finally, we have to import all of those CSS files in our application.sass.scss

app/assets/stylesheets/application.sass.scss

Chapter 2 complete!
