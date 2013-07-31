If you need to redirect back to the sitemap after deleting a page (performed on the edit page page), add a file called **app/controllers/koi/pages_controller.rb** to your app with the following content:

```ruby
class Koi::PagesController < Koi::AdminCrudController
  def destroy
    super do |format|
      format.html { redirect_to koi_engine.sitemap_nav_items_path }
    end
  end
end
```