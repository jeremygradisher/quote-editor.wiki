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


