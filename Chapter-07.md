# Flash messages with Hotwire

Tutorial: https://www.hotrails.dev/turbo-rails/flash-messages-hotwire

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

110. First of all, let's remove the lines we added at the beginning of the chapter to disable Turbo in the whole application:
```
// app/javascript/application.js

import "./controllers"
import "@hotwired/turbo-rails"
```

111. QuotesController#create action - Let's add the same flash message for the Turbo Stream format:
```
# app/controllers/quotes_controller.rb

def create
  @quote = current_company.quotes.build(quote_params)

  if @quote.save
    respond_to do |format|
      format.html { redirect_to quotes_path, notice: "Quote was successfully created." }
      format.turbo_stream { flash.now[:notice] = "Quote was successfully created." }
    end
  else
    render :new
  end
end
```
We use flash.now[:notice] here and not flash[:notice] because Turbo Stream responses don't redirect to other locations, so the flash has to appear on the page right now.

112. Let's use the prepend action in our tutorial:
```
<%# app/views/quotes/create.turbo_stream.erb %>

<%= turbo_stream.prepend "quotes", @quote %>
<%= turbo_stream.update Quote.new, "" %>
<%= turbo_stream.prepend "flash", partial: "layouts/flash" %>
```

113. This last line instructs Turbo to prepend to the DOM node of id flash the content of the layouts/flash partial. We currently don't have a DOM node of id flash, so we need to add it to the application's layout:
```
<!DOCTYPE html>
<html>
  <head>
    <!-- All the head code -->
  </head>

  <body>
    <%= render "layouts/navbar" %>

    <div id="flash" class="flash">
      <%= render "layouts/flash" %>
    </div>

    <%= yield %>
  </body>
</html>
```
Let's test in the browser and create two quotes very quickly. We should see the two flash messages appear on the screen and disappear when the animation ends!

114. Flash messages with Hotwire on the #update action - If we want to add flash messages to our #update action, we have to create a Turbo Stream view just like we did with the #create action. The first thing we need to do is to change the #update method in the controller:
```
def update
  if @quote.update(quote_params)
    respond_to do |format|
      format.html { redirect_to quotes_path, notice: "Quote was successfully updated." }
      format.turbo_stream { flash.now[:notice] = "Quote was successfully updated." }
    end
  else
    render :edit, status: :unprocessable_entity
  end
end
```

115. Now that our controller supports the Turbo Stream format, we have to create a Turbo Stream view:
```
<%# app/views/quotes/update.turbo_stream.erb %>

<%= turbo_stream.replace @quote %>
<%= turbo_stream.prepend "flash", partial: "layouts/flash" %>
```
Let's test it in our browser. As we can see, the quote is replaced when updated, and the flash message is rendered as expected!

116. Flash messages with Hotwire on the #destroy action - The code we will write for the #destroy action is similar to what we just wrote for the #create, and #update actions. Let's first add the flash message we want to display when the controller responds to a Turbo Stream request:
```
def destroy
  @quote.destroy

  respond_to do |format|
    format.html { redirect_to quotes_path, notice: "Quote was successfully destroyed." }
    format.turbo_stream { flash.now[:notice] = "Quote was successfully destroyed." }
  end
end
```

117. Just like for the #create and #update actions, we also have to prepend our new flash messages to the list of flash messages:
```
<%# app/views/quotes/destroy.turbo_stream.erb %>

<%= turbo_stream.remove @quote %>
<%= turbo_stream.prepend "flash", partial: "layouts/flash" %>
```
Let's test it in our browser, and it works as expected!

This line of code is repeated in three of our views already and has several reasons to change. For example, we could decide to use update instead of prepend, or change the path of the layouts/flash partial to components/flash.

To get immune to those changes, one strategy is to remove the duplication in our code. Removing duplication is commonly referred to as the DRY principle (Don't Repeat Yourself). That way, if layouts/flash later changes to components/flash, we only have a single place to change it.

118. In our example, we will remove duplication by creating a helper. We will define the method in the ApplicationHelper:
```
# app/helpers/application_helper.rb

module ApplicationHelper
  def render_turbo_stream_flash_messages
    turbo_stream.prepend "flash", partial: "layouts/flash"
  end
end
```

119. We can now use that helper in our three Turbo Stream views:
```
<%# app/views/quotes/create.turbo_stream.erb %>

<%= turbo_stream.prepend "quotes", @quote %>
<%= turbo_stream.update Quote.new, "" %>
<%= render_turbo_stream_flash_messages %>
<%# app/views/quotes/update.turbo_stream.erb %>
```
```
<%= turbo_stream.replace @quote %>
<%= render_turbo_stream_flash_messages %>
<%# app/views/quotes/destroy.turbo_stream.erb %>
```
```
<%= turbo_stream.remove @quote %>
<%= render_turbo_stream_flash_messages %>
```
With this helper, we can now safely change how our flash messages behave in our whole application. Our code now looks very clean, and we are done with flash messages!