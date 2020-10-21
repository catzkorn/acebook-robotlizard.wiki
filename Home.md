Welcome to the acebook-robotlizard wiki!




# Database:

## Create database (example):
- Creates the migrate files locally:
> bin/rails g model User email:string password:string first_name:string last_name:string ` 
- creates local database:
> bin/rails db:setup
- Populate local database (add "RAILS_ENV=test", for example, afterwards if one DB has not updated):
> bin/rails db:migrate 

- Then Deploy/push latest changes to Heroku:
> git add/commit/push

> rake run rake db:migrate

## Overview tips:
https://riptutorial.com/ruby-on-rails/example/6137/change-an-existing-column-s-type
> - rake db:migrate:status
> - rake db:migrate VERSION=20080906120000

## Remove deprecacy warnings

- rvm install 2.5.0
- rvm use 2.5.0
- bundle install (update bundler if needed)
- run rspec to test