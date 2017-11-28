### has_crud options

```ruby
has_crud orderable: true, 
         searchable: [:first_name, :last_name], 
         ajaxable: true,
         settings: true, 
         navigation: true  
```

| option | description |  
|--------|-------------|
| orderable | Allows index listing of records to be orderable. Requires `ordinal` field. |
| searchable | Exposes a search field on index listing page |
| ajaxable | Enables ajax on search form, returning results on every keyup |
| settings | Allows settings to be stored against the collection | 
| navigation | Allows records to be added via the sitemap interface |


### Custom field types

Fields in Koi can be configured in crud.config on the model:

```ruby
crud.config do
  fields gender: { type: :select, data: SuperHero::Gender }
end
```

This sets the "gender" field to a select and defines the dataset for the select menu.  

The list of field types are:
* `:basic_file`
* `:belongs_to`
* `:boolean`
* `:check_boxes`
* `:check_boxes_horizontal`
* `:date`
* `:datetime`
* `:file`
* `:hidden`
* `:image`
* `:inline`
* `:multiselect_association`
* `:nested`
* `:nice_tags`
* `:radio`
* `:radio_horizontal`
* `:readonly`
* `:rich_text`
* `:select`
* `:string`
* `:tags`
* `:uploader`

### Form Field Sizing 

You can set the size of a field by passing in `size`:

```ruby
crud.config do
  fields gender: { size: "small" }
end
```

The available sizes are:
* "x-small"
* "small"
* "medium" (the default)
* "large"

### Form Field Dynamic Display  

You can also implement show.js by passing in data attributes in `wrapper_data`:

```ruby
crud.config do
  fields gender: { wrapper_data: { show: "super_hero_is_alive" } }
end
```

### Page titles

Sometimes it doesn't make sense to use any field as a `to_s` which results in ugly titles like `Edit #<ApprenticeshipApplication:0x007f8edcc6fb20>`

```ruby
crud.config do
  config :admin do
    title show: "Apprenticeship Application"
    index title: "All Apprenticeship Applications"
    form  title: { edit: "Edit Apprenticeship Application", new: "New Apprenticeship Application" }
  end
end
```

### Actions

You can enable/disable various actions such as being able to create or edit:

```ruby
crud.config do
  config :admin do
    actions only: [:show, :edit, :new, :destroy, :index]
  end
end
```

### Index Relations

You can add links to nested relations in the index listing by using `relations`:

```ruby
crud.config do
  config :admin do
    index fields: [:title, :active],
          order: { created_at: :desc },
          relations: [:vehicles]
  end
end
```

### Pagination Options

```ruby
crud.config do
  per_page 10 # Affects front-end 
  config :admin do
    per_page 20 # Affects back-end
    page_list [10,50,80,100]
  end
end
```

### CSV Exports

Enable the CSV export button by setting exportable to true:

```ruby
crud.config do
  config :admin do
    exportable true
  end
end
```

You can hide or show fields for CSV exports:

```ruby
crud.config do
  config :admin do
    exportable true
    csv except: [:title]
  end
end
```

Update the CSV download button if needed:

```ruby
crud.config do
  config :admin do
    csv title: "Custom CSV button label"
  end
end
```

### Collection Charts

```ruby
crud.config do
  config :admin do
    reportable true
    charts [{
      span:      :created_at,
      field:     :id,
      strategy:  :count,
      colour:    "#f60",
      name:      "News Items Created",
      renderer:  "bar"
    }]
  end
end
```

### Dashboard Overviews

You can push data to the Koi dashboard by defining overviews in the model:

```ruby
crud.config do
  config :admin do
    reportable true
    overviews [{
      span:    :created_at
      name:    'Total Super Heroes Created',
      period:  :all_time,
      prefix:  "$",
      postfix: "%"
    }]
  end
end
```

### Inline Fields 

As of 2.3.7 you can customise how inline fields are rendered in the `show` partial by providing a `inline_show_label` method:

```ruby
def inline_show_label
  "#{product_category}: #{title}"
end
```

If there is no `inline_show_label` method, it will fallback to `inline_titleize` which will fallback again to `to_s`. 