## Another CRUD controller with Turbo Rails

Tutorial: https://www.hotrails.dev/turbo-rails/turbo-rails-crud

In this chapter, we will build the CRUD controller for the dates in our quotes. It is the perfect opportunity to practice what we have learned since the beginning of the tutorial!

### Creating the model
129. Let's start by creating a model named LineItemDate with a date field and a reference to the quote it belongs to. We add this reference because each line item date belongs to a quote, and each quote has many line item dates. Let's generate the migration:
```
bin/rails generate model LineItemDate quote:references date:date
```
Before running the rails db:migrate command, we must add some constraints on the migration file: