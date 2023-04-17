# Two ways to handle empty states with Hotwire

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