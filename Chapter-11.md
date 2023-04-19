Tutorial: https://www.hotrails.dev/turbo-rails/quote-totals-turbo-frames

## Adding a quote total with Turbo Frames

### We must use a Turbo Frame when we need Turbo to intercept clicks on links and form submissions for us.

For example, the content of the line_items/_line_item.html.erb partial must be wrapped inside a Turbo Frame because when we click on the "Edit" button for a line item, we want Turbo to replace the content of this Turbo Frame with the form extracted from the LineItems#edit page. This feature wouldn't work with a simple div.

On the other hand, we don't need a Turbo Frame when we only target an id of the DOM in a Turbo Stream view. For example, we didn't use a Turbo Frame for flash messages. Instead, we used a div with an id of flash to prepend new messages. We could have used a div with the id of quotes on the Quotes#index page instead of a Turbo Frame, because the quotes id is only used in Turbo Stream views to prepend quotes to the list. It never serves to intercept clicks on links and form submissions.

210. Before working with Turbo, let's add the sticky navbar to our Quotes#show page and take some time to design it: 
```
<%# app/views/quotes/show.html.erb %>

<main class="container">
  <!-- All the previous code -->
</main>

<%= render "quotes/total", quote: @quote %>
```

211. Let's add the markup for the partial containing the quote total:
```
<%# app/views/quotes/_total.html.erb %>

<footer class="quote-total">
  <div class="quote-total__inner container">
    <div>Total:</div>
    <div><%= number_to_currency quote.total_price %></div>
  </div>
</footer>
```
212. We need to add the #total_price method in the Quote model to be able to display the total amount for a quote:
```
# app/models/quote.rb

class Quote < ApplicationRecord
  # All the previous associations
  has_many :line_items, through: :line_item_dates

  # All the previous code

  def total_price
    line_items.sum(&:total_price)
  end
end
```

213. As we can see in the code we just added, the total price of a quote is the sum of the total prices of each line item of this quote. Let's make sure we implement the #total_price method for a single line item:
```
# app/models/line_item.rb

class LineItem < ApplicationRecord
  # All the previous code

  def total_price
    quantity * unit_price
  end
end
```

214. The total price of a single line item is its quantity times its unit price. Let's quickly add a few tests for the two methods we just implemented:
```
# test/models/line_item_test.rb

require "test_helper"

class LineItemTest < ActiveSupport::TestCase
  test "#total_price returns the total price of the line item" do
    assert_equal 250, line_items(:catering_today).total_price
  end
end
```
```
# test/models/quote_test.rb

require "test_helper"

class QuoteTest < ActiveSupport::TestCase
  test "#total_price returns the sum of the total price of all line items" do
    assert_equal 2500, quotes(:first).total_price
  end
end
```

215. Let's test in the browser, and we should now see the total price of the quote on our page. Let's style our sticky bar with CSS before moving to the next section:
```
// app/assets/stylesheets/components/_quote_total.scss

.quote-total {
  position: fixed;
  bottom: 0;
  width: 100%;

  font-size: var(--font-size-xl);
  font-weight: bold;
  background-color: var(--color-white);
  box-shadow: var(--shadow-large);

  padding-top: var(--space-xs);
  padding-bottom: var(--space-xs);

  @include media(tabletAndUp) {
    padding-top: var(--space-m);
    padding-bottom: var(--space-m);
  }

  &__inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
}
```

216. Let's not forget to import this file into our manifest file:
```
// app/assets/stylesheets/application.sass.scss

@import "components/quote_total";
```

217. Let's test it in our browser, and everything should work as expected except that we need a bit more margin in the bottom of our Quotes#show page for the last line item date not to overlap with the sticky bar containing the quote total. Let's add a utility class to add bottom margin when required:

```
// app/assets/stylesheets/utilities/_margins.scss

.mb-xxxxl {
  margin-bottom: var(--space-xxxxl);
}
```

218. Let's not forget to import this file inside our manifest file:
```
// app/assets/stylesheets/application.sass.scss
// All the previous code

// Utilities
@import "utilities/margins";
```

219. We can now use this utility class in our Quotes#show view:
```
<%# app/views/quotes/show.html.erb %>

<main class="container mb-xxxxl">
  <!-- All the previous code -->
</main>

<%= render "quotes/total", quote: @quote %>
```
Let's test in the browser. The quote's total amount is displayed as expected. However, the total isn't updated when we create, update or delete a line item.

### Updating our view with Turbo Streams

As mentioned in the previous section, we need to update the quote total when:

We create, update or delete a line item
We destroy a line item date as it may contain some line items

220. Updating independent pieces of the page is easy with Turbo Streams. Let's simply re-render the quotes/_total.html.erb partial every time we perform one of those operations:
```
<%# app/views/line_items/create.turbo_stream.erb %>

<%# All the previous code %>

<%= turbo_stream.update dom_id(@quote, :total) do %>
  <%= render "quotes/total", quote: @quote %>
<% end %>
```
```
<%# app/views/line_items/update.turbo_stream.erb %>

<%# All the previous code %>

<%= turbo_stream.update dom_id(@quote, :total) do %>
  <%= render "quotes/total", quote: @quote %>
<% end %>
```
```
<%# app/views/line_items/destroy.turbo_stream.erb %>

<%# All the previous code %>

<%= turbo_stream.update dom_id(@quote, :total) do %>
  <%= render "quotes/total", quote: @quote %>
<% end %>
```
```
<%# app/views/line_item_dates/destroy.turbo_stream.erb %>

<%# All the previous code %>

<%= turbo_stream.update dom_id(@quote, :total) do %>
  <%= render "quotes/total", quote: @quote %>
<% end %>
```

221. Let's not forget to add a Turbo Frame tag or a div to wrap the sticky navbar containing the quote total:
```
<%# app/views/quotes/show.html.erb %>

<main class="container mb-xxxxl">
  <!-- All the previous code -->
</main>

<%= turbo_frame_tag dom_id(@quote, :total) do %>
  <%= render "quotes/total", quote: @quote %>
<% end %>
```

222. Let's not forget to add a Turbo Frame tag or a div to wrap the sticky navbar containing the quote total:
```
<%# app/views/quotes/show.html.erb %>

<main class="container mb-xxxxl">
  <!-- All the previous code -->
</main>

<%= turbo_frame_tag dom_id(@quote, :total) do %>
  <%= render "quotes/total", quote: @quote %>
<% end %>
```

### Adding system tests to our application
223. Let's not forget to add a few more lines to our system tests to ensure our application behaves as expected. We want to make sure that the total amount of the quote is correctly updated right after we create, update, or delete a line item:
```
# test/system/line_items_test.rb

require "application_system_test_case"

class LineItemsTest < ApplicationSystemTestCase
  # All the previous code

  test "Creating a new line item" do
    # All the previous code
    assert_text number_to_currency(@quote.total_price)
  end

  test "Updating a line item" do
    # All the previous code
    assert_text number_to_currency(@quote.total_price)
  end

  test "Destroying a line item" do
    # All the previous code
    assert_text number_to_currency(@quote.total_price)
  end
end
```

224. We also want to make sure the quote total is updated when we destroy a line item date containing line items:
```
# test/system/line_item_dates_test.rb

require "application_system_test_case"

class LineItemDatesTest < ApplicationSystemTestCase
  # We must include this module to be able to use the
  # `number_to_currency` method in our test
  include ActionView::Helpers::NumberHelper

  # All the previous code

  test "Destroying a line item date" do
    # All the previous code
    assert_text number_to_currency(@quote.total_price)
  end
end
```

225. Let's run all of our tests one more time with the bin/rails test:all command. They should all be green!
```
bin/rails test:all
```

## Conclusion
This was the last chapter of this Turbo Rails tutorial inspired by a real-world project I had to work on! I hope you enjoyed reading it as much as I enjoyed writing it! I also hope that you learned a lot about Turbo!

If you want to deploy your application to Heroku, here is a [YouTube demo by DHH with a timestamp to where he talks about deployment on Heroku](https://www.youtube.com/watch?v=mpWFrUwAN88&t=1755s).

If you want to learn more about Hotwire and Turbo, I recommend having a look a the [hotwire-example-template](https://github.com/thoughtbot/hotwire-example-template) repository by [Sean Doyle](https://github.com/seanpdoyle) at Thoughtbot. All the examples in the repository are practical examples you will encounter in almost every Ruby on Rails application.

If you enjoyed this tutorial and got a lot of value from it, you can sponsor it directly from [my Github profile](https://github.com/alexandreruban). I will use your money to maintain this website and, maybe, create some more tutorials in the future!

Feel free to share this tutorial with everyone who might be interested!