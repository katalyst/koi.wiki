In this example, we'll add composable support to a `NewsItem` model.

### Migration

Add the required field to the database:

```
rails generate AddComposableDataToNewsItem composable_data:jsonb
rake db:migrate
```

### Model setup

Add the `composable` concern to your model:

```ruby
# app/models/news_item.rb
class NewsItem < ApplicationRecord
  has_crud composable: true
end
```

Add the list of components available for this model to your crud config:

```ruby
# app/models/news_item.rb
class NewsItem < ApplicationRecord
  has_crud composable: true
  crud.config do
    fields composable_data: { type: :composable }
    config :admin do
      form    fields: [:title, :composable_data],
              composable: [
                main: [:section, :text, :heading, :rich_text, :google_ad, :related_news_items]
              ]
    end
  end
end
```

### Add the composable partial to your view

```erb
<%= render "/shared/composables", sections: resource.composable_sections_with_drafts %>
```