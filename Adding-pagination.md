This example will use a module called "news".

In the **news_controller.rb** file add:

```ruby
def index
  @news = News.page(params[:page]).per(10)
end
```

The `per(10)` defines the number of items per page. 

In the view, **news.html.erb**:

```ruby
<%= paginate @news %>
```