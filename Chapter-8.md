# Two ways to handle empty states with Hotwire

Tutorial: https://www.hotrails.dev/turbo-rails/empty-states

In this chapter, we will learn two ways to handle empty states with Turbo. The first one uses Turbo Frames and Turbo Streams, and the second uses the only-child CSS pseudo-class.

## Empty states with Turbo Frames and Turbo Streams

120. The first thing we have to do is display the empty state only when there are no quotes on the page. To do this, let's create an empty state partial that we can then use on the Quotes#index page:
```
<%# app/views/quotes/_empty_state.html.erb %>

<div class="empty-state">
  <p class="empty-state__text">
    You don't have any quotes yet!
  </p>

  <%= link_to "Add quote", new_quote_path, class: "btn btn--primary" %>
</div>
```

121. We can now render this empty state only when the current user has no quote on the Quotes#index page:
```
<%# app/views/quotes/index.html.erb %>

<%= turbo_stream_from current_company, "quotes" %>

<div class="container">
  <div class="header">
    <h1>Quotes</h1>
    <%= link_to "New quote",
                new_quote_path,
                class: "btn btn--primary",
                data: { turbo_frame: dom_id(Quote.new) } %>
  </div>

  <%= turbo_frame_tag Quote.new do %>
    <% if @quotes.none? %>
      <%= render "quotes/empty_state" %>
    <% end %>
  <% end %>

  <%= turbo_frame_tag "quotes" do %>
    <%= render @quotes %>
  <% end %>
</div>
```

122. Before we test in the browser, let's also style our empty state to make it a bit nicer:
```
// app/assets/stylesheets/components/_empty_state.scss

.empty-state {
  padding: var(--space-m);
  border: var(--border);
  border-style: dashed;
  text-align: center;

  &__text {
    font-size: var(--font-size-l);
    color: var(--color-text-header);
    margin-bottom: var(--space-l);
    font-weight: bold;
  }
}
```

123. Let's not forget to import this file into our manifest file for the styles to apply:
```
// app/assets/stylesheets/application.sass.scss

// All the previous code
@import "components/empty_state";
```
We are now ready to experiment in the browser.

On the Quotes#index page, let's delete all the quotes. We can then click either on the "New quote" or "Add quote" button. We should see that the form to create a new quote replaces the empty state. If we submit a valid form, the created quote is prepended to the list of quotes, and the empty state isn't visible anymore!

124. However, there is a small improvement we could make. If we delete the quote we just created, the empty state does not appear back on the screen. We want the empty state to be always present when there is no quote on the page. To do this, we must instruct the destroy.turbo_stream.erb view to update the content of the Turbo Frame with id new_quote with the content of the quotes/empty_state partial when there are no quotes on the page:
```
<%# app/views/quotes/destroy.turbo_stream.erb %>

<%= turbo_stream.remove @quote %>
<%= render_turbo_stream_flash_messages %>

<% unless current_company.quotes.exists? %>
  <%= turbo_stream.update Quote.new do %>
    <%= render "quotes/empty_state" %>
  <% end %>
<% end %>
```

With those lines of code added, our empty state now behaves as we want!

However, there is one small issue with the current implementation that we could easily overlook. Since [Chapter 5](https://hotrails.dev/turbo-rails/turbo-streams) and [Chapter 6](https://hotrails.dev/turbo-rails/turbo-streams-security), we are streaming quotes creations, updates, and deletions made by all the users of our company on the Quotes#index page. Therefore, if someone creates a quote while we are on the empty page, the quote will be added to the list, and the empty state will still be visible on the page.

Let's discuss why this use case is important and how we can solve this in the next section.

## Empty states with the only-child CSS pseudo-class
Before we talk about the second way of handling empty states with Turbo, let's try to reproduce the issue in the browser. Let's navigate to the Quotes#index page and delete all the quotes. Let's then create a new quote from the console. The created quote is broadcasted to our view, and we see that both the created quote the empty state are visible on the page.

125. Let's start coding! First, we need to move the content of the quotes/empty_state partial to the quotes list:
```
<%# app/views/quotes/index.html.erb %>

<%= turbo_stream_from current_company, "quotes" %>

<div class="container">
  <div class="header">
    <h1>Quotes</h1>
    <%= link_to "New quote",
                new_quote_path,
                class: "btn btn--primary",
                data: { turbo_frame: dom_id(Quote.new) } %>
  </div>

  <%= turbo_frame_tag Quote.new %>

  <%= turbo_frame_tag "quotes" do %>
    <%= render "quotes/empty_state" %>
    <%= render @quotes %>
  <% end %>
</div>
```

126. Then, we have to use the :only-child pseudo-class in our CSS to show the empty state when it is the only child of the Turbo Frame with id quotes and hide it when it is not:
```
// app/assets/stylesheets/components/_empty_state.scss

.empty-state {
  padding: var(--space-m);
  border: var(--border);
  border-style: dashed;
  text-align: center;

  &__text {
    font-size: var(--font-size-l);
    color: var(--color-text-header);
    margin-bottom: var(--space-l);
    font-weight: bold;
  }

  &--only-child {
    display: none;

    &:only-child {
      display: revert;
    }
  }
}
```

127. In our empty state partial, we need the "Add quote" link to explicitly target the Turbo Frame with the id of new_quote as it is no longer a child of the Turbo Frame. We can achieve this thanks to the data-turbo-frame="new_quote" data attribute:
```
<%# app/views/quotes/_empty_state.html.erb %>

<div class="empty-state empty-state--only-child">
  <p class="empty-state__text">
    You don't have any quotes yet!
  </p>

  <%= link_to "Add quote",
              new_quote_path,
              class: "btn btn--primary",
              data: { turbo_frame: dom_id(Quote.new) } %>
</div>
```

128. We can also reset the content of the destroy.turbo_stream.erb view as we don't need any custom behavior anymore:
```
<%# app/views/quotes/destroy.turbo_stream.erb %>

<%= turbo_stream.remove @quote %>
<%= render_turbo_stream_flash_messages %>
```

We can now test the behavior in our browser:

When we have quotes in the list, the empty state is not visible
When we don't have quotes in the list, the empty state is visible
The best part is that we could achieve this behavior with CSS only!

## Wrap up
In this chapter, we saw two methods to manage empty states with Turbo Frames and Turbo Streams.

In the first method, we used Turbo Frames and Turbo Streams to precisely add/remove the empty state on the Quotes#index page when required. While this method is great in most cases, it might not be the best fit when HTML is broadcasted to the view.

In the second method, we leveraged the power of the :only-child CSS pseudo-class to do all the work for us. We didn't have to write any custom Turbo/Turbo Rails related code!

In the following three chapters, we will work on the Quotes#show page to finalize our quote editor! See you there!