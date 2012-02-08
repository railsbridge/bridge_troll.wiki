Not rely on scaffold to create the view. 

Rails is based on the model view controller architecture. 

Model: business logic and data. 

View: how the model is presented.

Controller: facilitates interaction between model and view.

$ rails new book_project
Creates a new app in a folder with the name book_project.

$ cd book_project
$ bundle install

$ rails generate model Book title:string author:string

$ rake db:migrate

Look in the directory. There's a book.rb model file, but no book controller or book views (like you'd get if

Now we'll create a new controller for the book. Create a new file in app/controllers/ and name it books_controller.rb ! Note the plural. (Model names are singular, while controller names are plural.)

class BooksController < ApplicationController
end

That's our controller file. It's a new class  It doesn't have any actions in it. The first thing we'll define is a method for the index page. Usually, the index page lists all the stuff in that model. 

By the way, to see what routes we have available in our app, run this: 
$ rake routes
Right now, if we run that, nothing happens. That's because we have no routes mapped in config/routes.rb! 

Now, open up config/routes.rb and add this line:
resources :books

So it looks like this: 
BookProject::Application.routes.draw do
  resources :books
end

Just adding the ''''resources :books'''' line creates all these routes! Type 
$ rake routes
again and see all your new book routes. 

