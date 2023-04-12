# Real-time updates with Turbo Streams

Tutorial: https://www.hotrails.dev/turbo-rails/turbo-streams

The Turbo Stream format allows, in combination with Action Cable, to make real-time updates to our web pages with just a few lines of code. Real-world applications are, for example, group chats, notifications, or email services.

On the Quotes#index page:

* Every time a colleague creates a quote, we want it to be prepended to our quotes list in real-time.
* Every time a colleague updates a quote, we want to see this update reflected on our quotes list in real-time.
* Every time a colleague deletes a quote, we want it to disappear from our quotes list in real-time.

56. We have to tell our Quote model to broadcast the HTML of the created quote to the users of our quote editor right after it was created. Let's update our Quote model:

```
# app/models/quote.rb

class Quote < ApplicationRecord
  # All the previous code

  after_create_commit -> { broadcast_prepend_to "quotes", partial: "quotes/quote", locals: { quote: self }, target: "quotes" }
end
```
It instructs our Ruby on Rails application that the HTML of the created quote should be broadcasted to users subscribed to the "quotes" stream and prepended to the DOM node with the id of "quotes".

57. For our users to subscribe to the "quotes" stream, we need to specify it in the Quotes#index view. Let's add a single line of code at the top of our view:
```
<%# app/views/quotes/index.html.erb %>

<%= turbo_stream_from "quotes" %>

<%# All the previous HTML markup %>
```





