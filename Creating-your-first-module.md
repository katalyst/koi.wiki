### Let's create a simple blog.

A run-down of the process is this:  

1. Generate koi:admin_controller  
1. Clean the generated admin route 
1. Modify the generated files as required  
1. Generate koi:controller with --skip-model
1. Clean the generated route
1. Modify the generated views as required  
1. Add the new module to the koi menu

### Generate koi:admin_controller

Use the koi:admin_controller generator to create the fields we want for our blog.  
The syntax is `rails g koi:admin_controller <model> <field_name:field_type...>`  

```
rails g koi:admin_controller blog_post title:string image_upload_id:integer image_upload_crop:string short_description:text description:text active:boolean
```

This will generate the admin_controller files, the model, some admin routes and everything you need to start CRUD-ing up some blog posts. 

### Clean the generated admin route

The generator create a route for us that we will clean up:

```
namespace(:admin) { resources :blog_posts }
```

This is great but we want our admin routes to be grouped together under a single `namespace :admin do` block, so find the existing `namespace :admin do` block and move it in there like so:

```
namespace :admin do
  resources :blog_posts
  resources :my_other_example_model
end
```

If your project is brand new and you don't have an `:admin` block yet now is a good time to start one. 

Run our migrations with a casual `rake db:migrate` and you should now be able to see a brand new blog posts admin page at `/admin/blog_posts/`. Neat! 

### Modifying the generated files 

The generator created the following files:

```
app/models/blog_post.rb
app/serializers/blog_post_serializer.rb
app/controllers/admin/blog_posts_controller.rb
```

Unless you're doing something quite complex, we shouldn't need to touch any files other than `app/models/blog_post.rb`, so let's jump in to that file and start customising. 

Let's add some validations. Title, short description and long description are good ones to require I think.
I'll also set up my fields using [[Crud Config]] and define a cropped image that the uploader creates. 

```
has_crud

validates :title, :short_description, :description, presence: true

crud.config do
  fields image_upload:    { type: :uploader, croppable: true },
         active:          { type: :boolean }

  config :admin do
    index   fields: [:title, :image, :active]
    form    fields: [:title, :image_upload, :short_description, :description, :active]
  end
end

def image
  unless image_upload_id.blank?
    image = Asset.find(image_upload_id).data 
    unless image_upload_crop.blank?
      image = image.thumb(image_upload_crop)
    end
    image 
  end
end

def to_s
  title
end
```

That's a nice looking form. 

### Generate koi:controller with --skip-model

Our back-end is looking great but now we need a front-end. We can generate the views and the routes using `koi:controller`. Make sure you pass in `--skip-model` otherwise the model file may get overwritten!

```
rails g koi:controller blog_post title:string image_upload_id:integer image_upload_crop:string short_description:text description:text active:boolean --skip-model
```

You'll notice this now generates our views and our front-end route!

### Clean the generated route

We'll lock the front-end out of the edit and new routes by explicitly stating what the user can access. 
I also want to be able to access blog_posts via /blog, which we can do by setting the path of the route:

```
resources :blog_posts, path: 'blog', only: [:index, :show] 
```

### Modify the generated views as required  

Since we've explicitly said what routes the user can access in our routes, we need to delete some of the files that were generated. Go ahead and delete these files:

```
views/blog_posts/_form.html.erb
views/blog_posts/edit.html.erb
views/blog_posts/new.html.erb
```

You'll need to go in to the remaining `index.html.erb` and `show.html.erb` and remove any links to those routes. 

### Add the new module to the koi menu

Finally we need to add the module to the koi menu. Open up `koi.rb` and add it to the list of modules:

```
Koi::Menu.items = {
  "Modules" => {
    "Blog" => "/admin/blog_posts",
    "My Example Module" => "/admin/my_example_module"
  }
}
```
You may need to restart the server for the menu change to show.