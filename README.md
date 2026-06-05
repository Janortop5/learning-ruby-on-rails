# Store

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

## Ruby version
3.3.4 Ruby version
8.0.5 Rails version

## System dependencies
- Install system dependencies using bundle install to install gems in Gemfile
```
bundle install
``` 

## Database creation
- Migrate the database
```
bin/rails db:migrate
```

## Database initialization
- Using the console add records to the database
```
bin/rails console
```
- Run in console the following:
```
User.create!(email_address: "you@example.org", password: "s3cr3t", password_confirmation: "s3cr3t")
product = Product.new(name: "T-Shirt")
product.save
product
Product.create(name: "Pants")
Product.all
Product.where(name: "Pants")
Product.order(name: :asc)
Product.find(1)
product = Product.find(1)
product.update(name: "Shoes")
Product.all
product = Product.find(1)
product.name = "T-Shirt"
product.save
product.destroy
Product.all
reload!
product = Product.new
product.save
product.errors
product.errors.full_messages
exit
```

## How to run the test suite
- Run the test suit
```
bin/rails test
```
- Run rubocop test and automatically fix offenses
```
bin/rubocop
bin/rubocop -a
```

## Start server
- Start the rails server
```
bin/rails server
```
- View store on http://localhost:3000

## Deployment instructions
- Deploy when familiar with kamal
```
bin/kamal setup
bin/kamal deploy
```
- Adding a User to Production



