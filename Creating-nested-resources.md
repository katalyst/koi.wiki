# How to make nested models

This describes how to set up a nested resource where categories has many products. 

## Categories set up

```bash
rails generate koi:admin_controller category name:string --orderable
```

The generator will add the route at the top of the file. Copy this into the admin namespace group

```ruby
resources :categories do
  collection { put 'sort' }
end
```

Add the new model to the initializer koi.rb so that it shows in the admin drop down

```ruby
Koi::Menu.items = {
  "Categories" => "/admin/categories"
}
```

## Products set up

```bash
rails generate koi:admin_controller product category_id:integer name:string description:text 
```

This should be nested in categories so go to routes and delete the generated resource at the top and nest it in categories

```ruby
resources :categories do
  put :sort, on: :collection
  resources :products 
end
```

## Update categories model

We now need to make the relationship and update crud.config so that it shows the related link to products on the categories index page.

```ruby
class Category < ActiveRecord::Base
  has_many :products

  crud.config do
    config :admin do
      index fields: [:name],
            relations: [:products]
    end
  end
end
```

## Update products controller

Inherited resources now needs to know about the relationship and you can do it like this

```ruby
class Admin::ProductsController < Koi::AdminCrudController
  belongs_to :category
end
```