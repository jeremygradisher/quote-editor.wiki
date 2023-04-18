Tutorial: https://www.hotrails.dev/turbo-rails/nested-turbo-frames

# Nested Turbo Frames

In this chapter, we will build our last CRUD controller for line items. As line items are nested in line item dates, we will have some interesting challenges to solve with Turbo Frames!

## Creating the model

169. We add a reference to the LineItemDate model because each line item belongs to a line item date, and each line item date has many line items. Let's generate the migration:
```
bin/rails generate model LineItem \
  line_item_date:references \
  name:string \
  description:text \
  quantity:integer \
  unit_price:decimal{10-2}
```

Before running the rails db:migrate command, we must add constraints to the name, quantity, and unit_price fields as we want them to always be present on each record. We can enforce this validation at the database level thanks to the null: false constraint.

170. The final migration should look like this:
```
# db/migrate/XXXXXXXXXXXXXX_create_line_items.rb

class CreateLineItems < ActiveRecord::Migration[7.0]
  def change
    create_table :line_items do |t|
      t.references :line_item_date, null: false, foreign_key: true
      t.string :name, null: false
      t.text :description
      t.integer :quantity, null: false
      t.decimal :unit_price, precision: 10, scale: 2, null: false

      t.timestamps
    end
  end
end
```

171. Now that our migration is ready, we can run it:
```
bin/rails db:migrate
```

172. Let's add the associations and the corresponding validations on the LineItem model:
```
# app/models/line_item.rb

class LineItem < ApplicationRecord
  belongs_to :line_item_date

  validates :name, presence: true
  validates :quantity, presence: true, numericality: { only_integer: true, greater_than: 0 }
  validates :unit_price, presence: true, numericality: { greater_than: 0 }

  delegate :quote, to: :line_item_date
end
```

The validations on the model enforce that:

The name, quantity, and unit_price fields must be present

The unit_price and quantity fields must be greater than zero

The quantity must be an integer

We also delegate the quote method to the LineItem#line_item_date method. That way, the two following lines are equivalent:
```
line_item.line_item_date.quote
line_item.quote
```

173. Now that our LineItem model is completed, let's add the has_many association on the LineItemDate model:
```
# app/models/line_item_date.rb

class LineItemDate < ApplicationRecord
  has_many :line_items, dependent: :destroy

  # All the previous code...
end
```

Our model layer is now complete! Let's next work on the routes.

174. 