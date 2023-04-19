Tutorial: https://www.hotrails.dev/turbo-rails/quote-totals-turbo-frames

## Adding a quote total with Turbo Frames

### We must use a Turbo Frame when we need Turbo to intercept clicks on links and form submissions for us.

For example, the content of the line_items/_line_item.html.erb partial must be wrapped inside a Turbo Frame because when we click on the "Edit" button for a line item, we want Turbo to replace the content of this Turbo Frame with the form extracted from the LineItems#edit page. This feature wouldn't work with a simple div.

On the other hand, we don't need a Turbo Frame when we only target an id of the DOM in a Turbo Stream view. For example, we didn't use a Turbo Frame for flash messages. Instead, we used a div with an id of flash to prepend new messages. We could have used a div with the id of quotes on the Quotes#index page instead of a Turbo Frame, because the quotes id is only used in Turbo Stream views to prepend quotes to the list. It never serves to intercept clicks on links and form submissions.

209. Before working with Turbo, let's add the sticky navbar to our Quotes#show page and take some time to design it:

