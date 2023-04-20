## Issue #1: I couldn't get the db to seed on Heroku

I was thinking I would be able to seed the db on Heroku with:
```
heroku run bin/rails db:seed -a affyex-quote-editor
```
But that was throwing an error:
```
Running bin/rails db:seed on ⬢ affyex-quote-editor... up, run.8339 (Basic)

== Seeding the database with fixtures ==
WARNING: Rails was not able to disable referential integrity.

This is most likely caused due to missing permissions.
Rails needs superuser privileges to disable referential integrity.

    cause: PG::InsufficientPrivilege: ERROR:  permission denied: "RI_ConstraintTrigger_a_14506133" is a system trigger


rails aborted!
```

### This worked to get data into Heroku DB:
I had to reset the db so nothing was in there:
```
heroku pg:reset -a affyex-quote-editor
```

And then push what I had in my local db:(quote_editor_development) to the db on heroku:(postgresql-convex-48779) for the app:(affyex-quote-editor)
```
heroku pg:push quote_editor_development postgresql-convex-48779 -a affyex-quote-editor
```

## Issue #2: I can't add users through rails console
I'm not 100% sure why that is. I believe it has something to do with the constraints. I feel like something like this should work:
```
User.create(email: 'example@example.com', encrypted_password: 'password', company_id: '888864084')
```
This is what it says. I can not make sense of it.
```
=> #<User id: nil, email: "example@example.com", created_at: nil, updated_at: nil, company_id: 888864084>
irb(main):017:0> User.create(email: 'example@example.com', encrypted_password: 'password', company_id: '888864084')
  TRANSACTION (0.2ms)  BEGIN
  User Exists? (0.5ms)  SELECT 1 AS one FROM "users" WHERE "users"."email" = $1 LIMIT $2  [["email", "example@example.com"], ["LIMIT", 1]]
  Company Load (0.2ms)  SELECT "companies".* FROM "companies" WHERE "companies"."id" = $1 LIMIT $2  [["id", 888864084], ["LIMIT", 1]]
  TRANSACTION (0.2ms)  ROLLBACK
=> #<User id: nil, email: "example@example.com", created_at: nil, updated_at: nil, company_id: 888864084>
```
These are the only constraints I see (null: false). There is nothing in the model:
```
create_table "users", force: :cascade do |t|
    t.string "email", default: "", null: false
    t.string "encrypted_password", default: "", null: false
    t.string "reset_password_token"
    t.datetime "reset_password_sent_at"
    t.datetime "remember_created_at"
    t.datetime "created_at", null: false
    t.datetime "updated_at", null: false
    t.bigint "company_id", null: false
    t.index ["company_id"], name: "index_users_on_company_id"
    t.index ["email"], name: "index_users_on_email", unique: true
    t.index ["reset_password_token"], name: "index_users_on_reset_password_token", unique: true
  end
```

## Issue #3: Flash messages not working on the login page.
If you have your username or password wrong and hit login, nothing happens. This is the bare minimum Devise set-up currently.

## Issue 4: Some of the Delete buttons have no "Are you sure?" which allows you to delete stuff by mistake.