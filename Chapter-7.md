# Flash messages with Hotwire

100. Before adding flash messages with Turbo, we need to make them work without Turbo, as we used to do before Ruby on Rails 7. To do this, we will disable Turbo on the whole application, as we learned in the [Turbo Drive chapter](https://www.hotrails.dev/turbo-rails/turbo-drive):
```
// app/javascript/application.js

import "./controllers"

// The two following lines disable Turbo on the whole application
import { Turbo } from "@hotwired/turbo-rails"
Turbo.session.drive = false
```
101. Even if flash messages are set appropriately, we currently don't display them in the views. Let's make sure we display those flash messages correctly for the HTML format before talking about Turbo. To do this, let's first create the flash message partial that will contain the markup for a single flash message:
```
<%# app/views/layouts/_flash.html.erb %>

<% flash.each do |flash_type, message| %>
  <div class="flash__message">
    <%= message %>
  </div>
<% end %>
```

102. We will render this flash message partial on every page of the application directly in the layout:
```
<!DOCTYPE html>
<html>
  <head>
    <!-- All the head code -->
  </head>

  <body>
    <%= render "layouts/navbar" %>

    <div class="flash">
      <%= render "layouts/flash" %>
    </div>

    <%= yield %>
  </body>
</html>
```

103. Let's test that everything is wired correctly by creating, updating, or destroying a quote. The flash message appears as expected! Let's add a little bit of CSS to make them nicer:
```
// app/assets/stylesheets/components/_flash.scss

.flash {
  position:fixed;
  top: 5rem;
  left: 50%;
  transform: translateX(-50%);

  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-s);

  max-width: 100%;
  width: max-content;
  padding: 0 var(--space-m);

  &__message {
    font-size: var(--font-size-s);
    color: var(--color-white);
    padding: var(--space-xs) var(--space-m);
    background-color: var(--color-dark);
    animation: appear-then-fade 4s both;
    border-radius: 999px;
  }
}
```

104. Let's add a file for animations in our CSS architecture:
```
// app/assets/stylesheets/config/_animations.scss

@keyframes appear-then-fade {
  0%, 100% {
    opacity:0
  }
  5%, 60% {
    opacity:1
  }
}
```

105. With those two files added, let's add them to our manifest file for them to be part of the CSS bundle:
```
// app/assets/stylesheets/application.sass.scss

@import "components/flash";
@import "config/animations";
```
Now that we added our CSS, let's test the display of our flash messages in the browser. Our flash messages are now styled appropriately!

106. This is where we will add the single line of JavaScript we need in the whole tutorial. We will create a small [Stimulus Controller](https://stimulus.hotwired.dev/handbook/introduction) that removes the flash message when the appear-then-fade animation ends.

To do this, let's type the command to generate a new Stimulus Controller called removals:
```
bin/rails generate stimulus removals
```

107. As we can see, we have a HelloController that was generated automatically when we created our application at the beginning of the tutorial with the bin/rails new command. Let's remove it as we won't need it:
```
bin/rails destroy stimulus hello
```

This command should remove our HelloController and update the controllers' index file:
```
// app/javascript/controllers/index.js

import { application } from "./application"

import RemovalsController from "./removals_controller.js"
application.register("removals", RemovalsController)
```
Note: There seems to be a small bug in Rails where the two lines that register the HelloController are not properly removed from the controllers' index file when running the bin/rails destroy stimulus hello command. If that's the case for you, you can simply remove them by hand or run the bin/rails stimulus:manifest:update command.

108. Let's now implement our Stimulus Controller:
```
// app/javascript/controllers/removals_controller.js

import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  remove() {
    this.element.remove()
  }
}
```

109. If that's a bit abstract for now, let's demonstrate how it works by using our controller on our flash messages to remove them from the DOM when their animation ends:
```
<%# app/views/layouts/_flash.html.erb %>

<% flash.each do |flash_type, message| %>
  <div
    class="flash__message"
    data-controller="removals"
    data-action="animationend->removals#remove"
  >
    <%= message %>
  </div>
<% end %>
```

---

## Flash messages with Turbo in Rails 7

