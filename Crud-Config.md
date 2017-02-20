### Field types

Fields in Koi can be configured in crud.config on the model:

```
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

### Sizing 

You can set the size of a field by passing in `size`:

```
crud.config do
  fields gender: { size: "small" }
end
```

The available sizes are:
* "x-small"
* "small"
* "medium" (the default)
* "large"

### Dynamic Display  

You can also implement show.js by passing in data attributes in `wrapper_data`:

```
crud.config do
  fields gender: { wrapper_data: { show: "super_hero_is_alive" } }
end
```

### Page titles

Sometimes it doesn't make sense to use any field as a `to_s` which results in ugly titles like `Edit #<ApprenticeshipApplication:0x007f8edcc6fb20>`

```
crud.config do
  config :admin do
    form    title: { edit: "Edit Apprenticeship Application", show: "Apprenticeship Application" }
  end
end
```

### Actions

You can enable/disable various actions such as being able to create or edit:

```
crud.config do
  config :admin do
    actions only: [:show, :edit, :new, :destroy, :index]
  end
end
```

### Relations

You can add links to nested relations in the index listing by using `relations`:

```
crud.config do
  config :admin do
    index fields: [:title, :active],
          order: { created_at: :desc },
          relations: [:vehicles]
  end
end
```

### CSV Exports

```
crud.config do
  config :admin do
    exportable true
  end
end
```

You can hide or show fields for CSV exports:

```
crud.config do
  config :admin do
    exportable true
    csv except: [:title]
  end
end
```

### Charts

```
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

```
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