Some quick helpers when using has:

### Adding Assets to a Module

```ruby
has :many, attributed: :images, orderable: true
```

Then make sure the config admin is displaying the new 'images' collection:

```ruby
config :admin do
  form  fields: [:images]
end
```

### Adding Collection of Modules to a Module

Given you have a page and wish to display FAQs within that page, you would setup as follows:

```ruby
has :many, nested: :faqs, orderable: :ordinal  
```

You now need to setup an FAQ Module as you normally would in Koi. As you may expect, the config admin fields section of your faq.rb model will determine which fields get displayed in the FAQs section when editing / creating a page.

Don't forget to add a page_id & ordinal (assuming order is a requirement) field to the migration when creating the FAQ module:

```ruby
def change
  create_table :faqs do |t|
    t.string  :title
    t.text    :description
    t.string  :ordinal
    t.integer :page_id
    ...
  end
end
```

  


 