### What are sections?

Sections are basic wrappers for components.
They can be used to group a set of components in to a stylable div on the front-end.
An example implementation might be a series of basic components in a grey-background, centred full-width banner.

Whenever you add a section to your composition, the section will contain all components down the list until a new section is found.

If you don't add a section to the top of your composition, one will be added for you with the default section_type of "body" that will contain all your components until the first section is found. If you don't add any sections at all then your entire composition will be nested inside a single "body" section.

Your resulting JSON will always have sections and will look something like this:

```json
[
  {
    "section_type": "body",
    "section_data": [
      {
        "component_type": "text",
        "body": "First block of text"
      },
      {
        "component_type": "text",
        "body": "Second block of text"
      },
    ]
  }
]
```

From a koi implementation point of view, **sections are optional**. If you aren't going to use them on the front-end, there's no reason to add the complexity of sections to the content entry process.

### Drafting

When marking a section as draft, it will mark all children components as draft too.  
This behaviour can be disabled with:

```ruby
Koi::ComposableContent.section_drafting_for_children = false
```

### Defining section types

You can add the following line to your config to customise the section types:

```ruby
Koi::ComposableContent.section_types = ["Large", "Medium", "Small"]
```

If you need to add other fields to your section type, you can simply customise the section component by registering another component named "Section":

```ruby
Koi::ComposableContent.register_components [
  {
    name: "Section",
    slug: "section",
    icon: "composable_section",
    primary: "section_type",
    fields: [
      {
        label: "Section Type",
        name: "section_type",
        type: "select",
        className: "form--auto",
        data: ["large", "medium", "small"],
      },
      {
        label: "Background Image",
        name: "background_image",
        type: "asset",
      },
    ]
  },
]
```

### Changing fallback section type

As mentioned above, when there is no initial section in your composition, an automatic "body" section will be created behind-the-scenes. If you've customised your sections you may not have a "body" section so you may want to change the default fallback section:

```ruby
#config/initializers/koi/composable_components.rb
Koi::ComposableContent.fallback_section_type = "my_custom_fallback"
```