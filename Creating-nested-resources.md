# How to make nested models

This describes how to set up a nested resource where categories has many products. 

### Categories Koi Scaffold

```bash
rails generate koi:admin_controller category name:string --orderable
```

Remove the default route added by the generator and add this.

```ruby
# config/routes.rb
namespace :admin do
  resources :categories do
    collection { put 'sort' }
  end
end
```

Add the new path to the initializer koi.rb so that it shows in the admin module drop down

```ruby
# config/initializers/koi.rb
Koi::Menu.items = {
  "Categories" => "/admin/categories"
}
```

### Products Koi Scaffold

```bash
rails generate koi:admin_controller product category_id:integer name:string description:text 
```

Remove the default route added by the generator and add this. Make sure you nest _resources :products_ route within categories namespace.

```ruby
# config/routes.rb
namespace :admin do
  resources :categories do
    put :sort, on: :collection
    resources :products
  end
end
```

### Update categories model

We now need to add the relationship and update crud.config so that it shows the related link to products on the categories index page and a back button on products index page.

```ruby
# app/model/category.rb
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

**NOTE:** The relations field only works to one level deep, so if resources are nested more deeply, it may be necessary to add some additional routing.

```ruby
resources :categories do
  resources :products, only: [:index, :sort] do
    collection { put 'sort' }
  end
end
resources :products, except: [:index] do
  resources :variants
end
```
Since the target of the `Back` button from the second level of nesting (`variants` here) is automatically generated, it may also require an additional route *before* these blocks which redirects back to the upper root instead, e.g.

```ruby
# inside namespace :admin
get '/products', to: redirect('/admin/categories')
```
Deeply nested resources should be avoided where possible; consider using the inline option if the models are simple enough. This solution is for where the models are complex enough to require separate forms.

### Update products controller

Inherited resources now needs to know about the relationship and you can add it like this

```ruby
# app/controllers/admin/products_controller.rb
class Admin::ProductsController < Koi::AdminCrudController
  belongs_to :category
end
```