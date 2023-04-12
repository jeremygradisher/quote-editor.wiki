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
We will only need the two companies we talked about in introduction: KPMG and PwC. Let's add them to our companies.yml fixture file:
```
# test/fixtures/companies.yml

kpmg:
  name: KPMG

pwc:
  name: PwC
```
We only need those two companies to make our real-world example work. To talk about Turbo Streams and security, we don't need to create the full CRUD in the CompaniesController and the associated views. Let's continue by adding users to our application.

