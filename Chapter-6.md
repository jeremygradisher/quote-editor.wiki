# Turbo Streams and security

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