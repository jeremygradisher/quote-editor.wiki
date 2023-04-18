# Turbo Streams and security

Tutorial: https://www.hotrails.dev/turbo-rails/turbo-streams-security

## Adding companies to our Rails application
63. Let's create the Company model:
```
rails generate model Company name
```
64. Let's edit the migration because we want our companies always to have a name. It is good to enforce this at the database level by adding null: false as a database constraint. It will prevent any companies from having an empty name if, for some reason, validations are skipped:
```
# db/migrate/XXXXXXXXXXXXXX_create_companies.rb

class CreateCompanies < ActiveRecord::Migration[7.0]
  def change
    create_table :companies do |t|
      t.string :name, null: false

      t.timestamps
    end
  end
end
```
65. We can now run the migration:
```
rails db:migrate
```
66. Let's not forget to add the presence validation for the name in the Company model:
```
# app/models/company.rb

class Company < ApplicationRecord
  validates :name, presence: true
end
```
67. We will only need the two companies we talked about in introduction: KPMG and PwC. Let's add them to our companies.yml fixture file:
```
# test/fixtures/companies.yml

kpmg:
  name: KPMG

pwc:
  name: PwC
```
We only need those two companies to make our real-world example work. To talk about Turbo Streams and security, we don't need to create the full CRUD in the CompaniesController and the associated views. Let's continue by adding users to our application.

## Adding users to our application with Devise
We will use the very popular and widely used [Devise gem](https://github.com/heartcombo/devise) to add users to our application and authenticate them.

68. Let's add it into our Gemfile:
```
# Gemfile

gem "devise", "~> 4.8.1"
```
69. Let's now install the gem:
```
bundle install
bin/rails generate devise:install
```
70. We can now generate the User model with the Devise generators:
```
bin/rails generate devise User
bin/rails db:migrate
```
Now that we have our User model in place, we need a view to sign in to match the sketches we described in the introduction. We won't allow users to register because we would have to code the logic to attach new users to their companies. We don't need all this work to talk about Turbo Streams and security, so let's keep things simple.

We just need users in our seeds and a way to log in. Therefore, we will disable all the Devise features for our User model except two of them:

- The feature to sign in users (:database_authenticatable)
- The feature to validate the email and password using Devise built-in validations (:validatable)
71. Here is how our User model should look like:
```
# app/models/user.rb

class User < ApplicationRecord
  devise :database_authenticatable, :validatable
end
```
72. Last but not least, let's create the fixtures we talked about in the introduction:
```
# test/fixtures/users.yml

accountant:
  email: accountant@kpmg.com
  encrypted_password: <%= Devise::Encryptor.digest(User, 'password') %>

manager:
  email: manager@kpmg.com
  encrypted_password: <%= Devise::Encryptor.digest(User, 'password') %>

eavesdropper:
  email: eavesdropper@pwc.com
  encrypted_password: <%= Devise::Encryptor.digest(User, 'password') %>
```
Devise stores the encrypted_password field in the users database table for security reasons. If we want our fixtures to have the string "password" as a password, we need to use the same method the Devise gem would use to encrypt the password in our fixtures. This is why we use the Devise::Encryptor.digest method here.

With our User model complete, we have to add the associations between users, companies, and quotes. That's what we will do in the next section.

---

Note: When logging in with users, you might encounter a redirection bug when submitting an invalid form. This is because the Devise gem does not support Turbo yet (version 4.8.1). The easiest way to prevent this bug is to disable Turbo on Devise forms by setting the data-turbo attribute to false on Devise forms, as we learned in the [Turbo Drive chapter](https://www.hotrails.dev/turbo-rails/turbo-drive).

We won't do it in our Tutorial, but if we pushed our app to production, we would have to do it before real users try our app.

---

Users, companies and, quotes associations<br>
73. We don't have any associations between our User, Company, and Quote models. Let's generate two migrations to be able to add those associations.
```
bin/rails generate migration add_company_reference_to_quotes company:references
bin/rails generate migration add_company_reference_to_users  company:references
```
The first migration will add the company_id foreign key to quotes, and the second will add the company_id foreign key to users. Thanks to the Rails generators, those two migrations are ready for a migration:
```
bin/rails db:migrate
```
Note: The migrations will fail if we have some users or quotes in our database because the two migration files specify null: false as a constraint for the company_id foreign key on users and quotes. The quotes or users in our database currently have a blank company_id which clashes with the new constraint.

74. If our project were a real application already in production, we would have to first populate the company_id field for all users and quotes before adding the null: false constraint. As our application is not yet in production, we can simply drop the database, re-create it and rerun our migration:
```
bin/rails db:drop db:create db:migrate
```
Our migration now runs successfully!

---

75. Now that our migrations pass and our database schema is complete, let's add the associations on the User, Company, and Quote models:
```
# app/models/user.rb

class User < ApplicationRecord
  devise :database_authenticatable, :validatable

  belongs_to :company
end
```
```
# app/models/company.rb

class Company < ApplicationRecord
  has_many :users, dependent: :destroy
  has_many :quotes, dependent: :destroy

  validates :name, presence: true
end
```
```
# app/models/quote.rb

class Quote < ApplicationRecord
  belongs_to :company

  # All the previous code
end
```

76. Let's update our fixtures accordingly. For our users' fixtures, we mentioned in the introduction that our accountant and our manager should belong to KPMG. On the other hand, our eavesdropper should belong to PwC. This is very easy to do with fixtures:
```
# test/fixtures/users.yml

accountant:
  company: kpmg
  email: accountant@kpmg.com
  encrypted_password: <%= Devise::Encryptor.digest(User, 'password') %>

manager:
  company: kpmg
  email: manager@kpmg.com
  encrypted_password: <%= Devise::Encryptor.digest(User, 'password') %>

eavesdropper:
  company: pwc
  email: eavesdropper@pwc.com
  encrypted_password: <%= Devise::Encryptor.digest(User, 'password') %>
```

77. Let's also update our quotes fixtures as they belong to a company. All the quotes we used until now will belong to KPMG, and PwC won't have any quotes by default:
```
# test/fixtures/quotes.yml

first:
  company: kpmg
  name: First quote

second:
  company: kpmg
  name: Second quote

third:
  company: kpmg
  name: Third quote
```
Our fixtures are now ready. Let's seed the database by running rails db:seed in the console. Everything is set up!
```
rails db:seed
```

## Adding a home page to our application

Now that we have users in the application, we must help them easily sign in. As described in the sketches from the beginning of the chapter:

Users must be authenticated to access the quote editor, and they should only see quotes that belong to their company.

Users must be able to navigate to the sign-in form from the home page even when they are not authenticated.

78. To solve the first bullet point above, we need to ensure our users are authenticated everywhere on the whole application. Let's enforce that in the ApplicationController thanks to the Devise method authenticate_user!:
```
# app/controllers/application_controller.rb

class ApplicationController < ActionController::Base
  before_action :authenticate_user!
end
```

79. To solve the second bullet point, we need unauthenticated users to be able to access the login form; otherwise, they couldn't sign in. Let's add an exception to our callback:
```
# app/controllers/application_controller.rb

class ApplicationController < ActionController::Base
  before_action :authenticate_user!, unless: :devise_controller?
end
```

80. We also need a home page from which our users can navigate to the sign-in form. Let's create a PagesController with a home action as a root path. This controller is public, so we will skip the need to be authenticated:
```
# app/controllers/pages_controller.rb

class PagesController < ApplicationController
  skip_before_action :authenticate_user!

  def home
  end
end
```

81. Let's now make the home action the root path of our application:
```
# config/routes.rb

Rails.application.routes.draw do
  root to: "pages#home"

  # All the other routes
end
```

82. Finally, let's add the corresponding view and make it look like our sketches:
```
<%# app/views/pages/home.html.erb %>

<main class="container">
  <h1>Quote editor</h1>
  <p>A blazing fast quote editor built with Hotwire</p>

  <% if user_signed_in? %>
    <%= link_to "View quotes", quotes_path, class: "btn btn--dark" %>
  <% else %>
    <%= link_to "Sign in", new_user_session_path, class: "btn btn--dark" %>
  <% end %>
</main>
```

83. Let's first add the markup for our navbar. We will first use placeholders for the company's name and the current user's name, but we will change that soon. For now, let's focus on the HTML:
```
<%# app/views/layouts/_navbar.html.erb %>

<header class="navbar">
  <% if user_signed_in? %>
    <div class="navbar__brand">
      Company name
    </div>
    <div class="navbar__name">
      Current user name
    </div>
    <%= button_to "Sign out",
                  destroy_user_session_path,
                  method: :delete,
                  class: "btn btn--dark" %>
  <% else %>
    <%= link_to "Sign in",
                new_user_session_path,
                class: "btn btn--dark navbar__right" %>
  <% end %>
</header>
```

84. To render our navbar on every page of our application, we can render it directly from the application's layout:
```
<%# app/views/layouts/application.html.erb %>

<!DOCTYPE html>
<html>
  <!-- All the <head> content -->

  <body>
    <%= render "layouts/navbar" %>
    <%= yield %>
  </body>
</html>
```

85. Now that our navbar is displayed on the whole application, we will write a little bit of CSS to style it:
```
// app/assets/stylesheets/components/_navbar.scss

.navbar {
  display: flex;
  align-items: center;
  box-shadow: var(--shadow-large);
  padding: var(--space-xs) var(--space-m);
  margin-bottom: var(--space-xxl);
  background-color: (var(--color-white));

  &__brand {
    font-weight: bold;
    font-size: var(--font-size-xl);
    color: var(--color-text-header);
  }

  &__name {
    font-weight: bold;
    margin-left: auto;
    margin-right: var(--space-s);
    color: var(--color-text-header);
  }

  &__right {
    margin-left: auto;
  }
}
```

86. Let's not forget to import this CSS file into our manifest file:
```
// app/assets/stylesheets/application.sass.scss

// All the previous imports
@import "components/navbar";
```

87. Before we test, let's make sure our seeds are ready with the bin/rails db:seed command.
```
bin/rails db:seed
```
Let's sign in with our accountant user. To do this, let's navigate to the home page and click on the "Sign in" button. Let's enter the email (accountant@kpmg.com) and the password (password) for the accountant fixture n the sign in page. Our navbar looks nice, but we still need to change the company's name and current user's name dynamically.

88. Let's start with the easiest one: the name of the current_user. We will use it to see which user fixture is logged in to make it easier for us in development. Let's add a #name method to our User model to guess the user's name from the email address:
```
# app/models/user.rb

class User < ApplicationRecord
  devise :database_authenticatable, :validatable

  belongs_to :company

  def name
    email.split("@").first.capitalize
  end
end
```

89. We can also add a test to our method to ensure it behaves as we expect:
```
# test/models/user_test.rb

require "test_helper"

class UserTest < ActiveSupport::TestCase
  test "name" do
    assert_equal "Accountant", users(:accountant).name
  end
end
```

90. Now that we are sure our method displays the correct result, we can update the HTML in our navbar:
```
<%# app/views/layouts/_navbar.html.erb %>

<header class="navbar">
  <% if user_signed_in? %>
    <div class="navbar__brand">
      Company name
    </div>
    <div class="navbar__name">
      <%= current_user.name %>
    </div>
    <%= button_to "Sign out",
                  destroy_user_session_path,
                  method: :delete,
                  class: "btn btn--dark" %>
  <% else %>
    <%= link_to "Sign in",
                new_user_session_path,
                class: "btn btn--dark navbar__right" %>
  <% end %>
</header>
```

91. Let's add this logic into the ApplicationController as we will use the current_company method later in our controllers and views. To use the current_company method in our views, we need to turn it into a helper. We can do that thanks to the helper_method method:
```
# app/controllers/application_controller.rb

class ApplicationController < ActionController::Base
  before_action :authenticate_user!, unless: :devise_controller?

  private

  def current_company
    @current_company ||= current_user.company if user_signed_in?
  end
  helper_method :current_company
end

```

92. Now that we have our current_company helper, we can use it in our views and especially in our navbar:
```
<%# app/views/layouts/_navbar.html.erb %>

<header class="navbar">
  <% if user_signed_in? %>
    <div class="navbar__brand">
      <%= current_company.name %>
    </div>
    <div class="navbar__name">
      <%= current_user.name %>
    </div>
    <%= button_to "Sign out",
                  destroy_user_session_path,
                  method: :delete,
                  class: "btn btn--dark" %>
  <% else %>
    <%= link_to "Sign in",
                new_user_session_path,
                class: "btn btn--dark navbar__right" %>
  <% end %>
</header>
```

## Fixing our tests
Our system tests are currently broken! Let's run them with the bin/rails test:system command.

The first error we might notice is that our users now need to sign in before manipulating quotes. To sign in users in system tests, we will rely on helpers from the Warden gem to avoid coding them ourselves. Devise is built on top of Warden and the Warden::Test::Helpers module contains helpers that will help us login users in our tests thanks to the login_as method.

93. To use them, let's first include Warden::Test::Helpers in our ApplicationSystemTestCase class.

```
# test/application_system_test_case.rb

require "test_helper"

class ApplicationSystemTestCase < ActionDispatch::SystemTestCase
  include Warden::Test::Helpers

  driven_by :selenium, using: :headless_chrome, screen_size: [1400, 1400]
end
```

94. We can now use the helpers from the Warden::Test::Helpers module in our system tests as all of our system tests classes inherit from ApplicationSystemTestCase. What we need to do, is to log in our accountant user before each test run in the quote system test. To do this, we will use the login_as helper from the Warden::Test::Helpers in the setup block:
```
# test/system/quotes_test.rb

require "application_system_test_case"

class QuotesTest < ApplicationSystemTestCase
  setup do
    login_as users(:accountant)
    @quote = Quote.ordered.first
  end

  # All the previous code
end
```

Let's rerun the system tests with the bin/rails test:system command. Some tests are still failing because we require quotes to be associated with a company. Let's update the QuotesController to use the association with the Company model.

95. The QuotesController#index method should only show the quotes that belong to the current user's company. Let's use the associations for this:
```
# app/controllers/quotes_controller.rb

def index
  @quotes = current_company.quotes.ordered
end
```

96. Also, when creating the quote, we need to make sure the quote is associated with the current user's company:
```
# app/controllers/quotes_controller.rb

def create
  # Only this first line changes to make sure the association is created
  @quote = current_company.quotes.build(quote_params)

  if @quote.save
    respond_to do |format|
      format.html { redirect_to quotes_path, notice: "Quote was successfully created." }
      format.turbo_stream
    end
  else
    render :new
  end
end
```

97. For all the other actions, we must ensure the quote we manipulate is scoped to the current_company to prevent users from manipulating quotes that don't belong to their company, thus avoiding security issues:
```
class QuotesController < ApplicationController
  before_action :set_quote, only: [:show, :edit, :update, :destroy]
  # All the previous code

  private

  def set_quote
    # We must use current_company.quotes here instead of Quote
    # for security reasons
    @quote = current_company.quotes.find(params[:id])
  end

  # All the previous code
end
```

Let's run our system tests one more time with the bin/rails test:system command. All should be green. Let's run all of our tests with the bin/rails test:all command. They all pass! We are now ready to discuss Turbo Streams and security.
```
bin/rails test:system

bin/rails test:all
```

## Security and Turbo Streams

98. We want to have the same signed-stream-name for the accountant and the manager and a different one for the eavesdropper. To do this, we have to change the stream name where the quotes' HTML will be broadcasted. Doing this with turbo-rails is very simple:
```
class Quote < ApplicationRecord
  # All the previous code

  broadcasts_to ->(quote) { [quote.company, "quotes"] }, inserts_by: :prepend
end
```

99. To make our feature work again, we need to update the turbo_stream_from in the Quotes#index page as we just changed the stream name in our Quotes#index view to match the values inside the lambda:
```
<%# app/views/quotes/index.html.erb %>

<%= turbo_stream_from current_company, "quotes" %>
```

## Wrap up
Turbo Streams are a fantastic tool, but we need to be careful who we broadcast information to if we don't want to create significant security issues.

In this chapter, we saw that this should be configured in the model callbacks that trigger the broadcastings. The lambda in the first argument of the broadcasts_to method should return the same value for users who share broadcastings and a different one for users who should not share the broadcastings.