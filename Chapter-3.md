Turbo Drive - https://www.hotrails.dev/turbo-rails/turbo-drive<br>
In this chapter, we will explain what Turbo Drive is and how it speeds up our Ruby on Rails applications by converting all link clicks and form submissions into AJAX requests.

Understanding what Turbo Drive is
Turbo Drive is the first part of Turbo, which gets installed by default in Rails 7 applications, as we can see in our Gemfile and our JavaScript manifest file application.js:

By default, Turbo Drive speeds up our Ruby on Rails applications by converting all link clicks and form submissions into AJAX requests. That means that our CRUD application from the first chapter is already a single-page application, and we had no custom code to write.

With Turbo Drive, our Ruby on Rails applications will be fast by default because the HTML page we first visit won't be completely refreshed. When Turbo Drive intercepts a link click or a form submission, the response to the AJAX request will only serve to replace the <body> of the HTML page. In most cases, the <head> of the current HTML page won't change, resulting in a considerable performance improvement: the requests to download the fonts, CSS, and JavaScript files will only be made once when we first access the website.

Turbo Drive works by intercepting "click" events on links and "submit" events on forms.

## Disabling Turbo Drive
We may want to disable Turbo Drive for certain link clicks or form submissions in some cases. For example, this can be the case when working with gems that don't support Turbo Drive yet.

At the time writing this chapter, the Devise gem does not support Turbo Drive. A good workaround is to disable Turbo Drive on Devise forms such as the sign-in and sign-up forms. We will come back to this problem in a future chapter but for now, let's learn how to disable Turbo Drive on specific links and forms.

To disable Turbo Drive on a link or a form, we need to add the data-turbo="false" data attribute on it.

On the Quotes#index page, let's disable Turbo Drive on the "New quote" link:
```
<main class="container">
  <div class="header">
    <h1>Quotes</h1>
    <%= link_to "New quote",
                new_quote_path,
                class: "btn btn--primary",
                data: { turbo: false } %>
  </div>

  <%= render @quotes %>
</main>
```
You can see if turbo:false that the page refreshes when clicking "New Quote"

We demonstrated what Turbo Drive does for us in brand new Ruby on Rails 7 applications.

-It converts all link clicks and form submissions into AJAX requests to speed up our application<br>
-It prevents the browser from making too many requests to load CSS and JavaScript files<br>
The best part is that we didn't have to write any custom code. We get this benefit for free!

## Disable Turbo Drive
Note: It is also possible to disable Turbo Drive for the whole application, even though I don't recommend doing it as you will lose the speed benefits Turbo Drive provides.

To disable Turbo Drive on the whole application, we have to add two lines of config to our JavaScript code. You can, for example, do it directly in the manifest file:
```
// app/javascript/application.js

import { Turbo } from "@hotwired/turbo-rails"
Turbo.session.drive = false
```
## Reloading the page with data-turbo-track="reload"
In most cases, Turbo Drive only replaces the \<body> of the HTML page and leaves the \<head> unchanged. I say in most cases because there are situations where we want Turbo Drive to notice changes on the \<head> of our web pages.

Let's take the example of a deployment where we change the CSS of our application. Thanks to the asset pipeline, the path to our CSS bundle will change from /assets/application-oldfingerprint.css to /assets/application-newfingerprint.css. However, if the \<head> never changed, users that were on the website before the deployment and who remained on the website after the deployment would still be using the old CSS bundle as no request to download the new bundle would be sent. This could harm the user experience as users would use outdated CSS. We have the same problem with our JavaScript bundle.

To solve this problem, on every new request, Turbo Drive compares the DOM elements with data-turbo-track="reload" in the \<head> of the current HTML page and the \<head> of the response. If there are differences, Turbo Drive will reload the whole page.

Let's now make a silly temporary change to our CSS manifest to simulate a change in our CSS bundle and a deployment by, for example, importing the code for the .btn component twice:
```
// app/assets/stylesheets/application.sass.scss

// Remove the double import after the experiment
@import "components/btn";
@import "components/btn";
```

Next time we click on a link, we should see a complete page reload. Let's test it and see that it works! Turbo Drive is a fantastic piece of software!

## Changing the style of the Turbo Drive progress bar
As Turbo Drive overrides the browser's default behavior for link clicks and form submissions, the browser's default progress bar/loaders won't work as expected anymore.

Turbo has our back and has a built-in replacement for the browser's default progress bar, and we can style it to meet our application's design system! Let's style the Turbo Drive progress bar before moving to the next chapter:

33. A good way to see we succeeded in adding styles to the Turbo progress bar is to temporarily add sleep 3 to our controller actions for the progress bar to appear for at least 3 seconds:
```
# app/controllers/application_controller.rb

class ApplicationController < ActionController::Base
  # Add this line to see the progress bar long enough
  # and remove it when it has the expected styles
  before_action -> { sleep 3 }
end
```

That's it, our progress bar is styled and matches our design system! We can now remove the sleep 3 piece of code.

Chapter 3 complete!
