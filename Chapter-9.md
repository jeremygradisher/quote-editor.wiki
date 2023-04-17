## Another CRUD controller with Turbo Rails

Tutorial: https://www.hotrails.dev/turbo-rails/turbo-rails-crud

In this chapter, we will build the CRUD controller for the dates in our quotes. It is the perfect opportunity to practice what we have learned since the beginning of the tutorial!

### Creating the model
129. Let's start by creating a model named LineItemDate with a date field and a reference to the quote it belongs to. We add this reference because each line item date belongs to a quote, and each quote has many line item dates. Let's generate the migration:
```
bin/rails generate model LineItemDate quote:references date:date
```
Before running the rails db:migrate command, we must add some constraints on the migration file:

The date must be present on every LineItemDate record. We will add some validations in the model, but we should still add the null: false constraint to enforce the presence of the date at the database level even if, for some reasons, validations are skipped.

We want to prevent a quote from having multiple times the same date. To enforce this at the database level, we add a uniqueness constraint for the couple quote_id and date.

We want to be able to order line item dates by ascending date. We should add an index on the database field for performance reasons when 
we know we will use it for ordering purposes.

130. The final migration looks like this:
```
# db/migrate/XXXXXXXXXXXXXX_create_line_item_dates.rb

class CreateLineItemDates < ActiveRecord::Migration[7.0]
  def change
    create_table :line_item_dates do |t|
      t.references :quote, null: false, foreign_key: true
      # Adding null: false constraint on date
      t.date :date, null: false

      t.timestamps
    end

    # Adding uniqueness constraint for the couple date and quote_id
    add_index :line_item_dates, [:date, :quote_id], unique: true
    # Adding index to the date field for performance reasons
    add_index :line_item_dates, :date
  end
end
```

131. Now that our migration is ready, we can run it:
```
bin/rails db:migrate
```

132. Let's add the associations and the corresponding validations on the LineItemDate model and a scope to order our line item dates in the ascending order:
```
# app/models/line_item_date.rb

class LineItemDate < ApplicationRecord
  belongs_to :quote

  validates :date, presence: true, uniqueness: { scope: :quote_id }

  scope :ordered, -> { order(date: :asc) }
end
```

The validation line here enforces that:

The date must be present on each line item date thanks to the presence: true option
A quote won't be able to have the same date twice thanks to the uniqueness: { scope: :quote_id } option

133. Let's now add the has_many association on the Quote model:
```
# app/models/quote.rb

class Quote < ApplicationRecord
  has_many :line_item_dates, dependent: :destroy

  # All the previous code...
end
```
Our model layer is now complete! Let's next work on the routes.

## Adding routes for line item dates

We want to perform all the seven CRUD actions on the LineItemDate model except two of them:

We won't need the LineItemDates#index action as all dates will already be present on the Quotes#show page.

We won't need the LineItemDates#show action as it would make no sense for us to view a single line item date. We always want to see the quote as a whole.

Those two exceptions are reflected in the routes file below:
```
# config/routes.rb

Rails.application.routes.draw do
  # All the previous routes

  resources :quotes do
    resources :line_item_dates, except: [:index, :show]
  end
end
```

This is a very clean routes file as we only use RESTful resources. In the next section, we will add some fake data to our fixtures and our seeds to be able to design our Quotes#show page!


