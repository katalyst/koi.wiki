## Getting the data

### Raw JSON

You can access the json data directly using `resource.composable_json`  
This can be useful if you're passing the whole content to something like a react component.

You can take advantage of `JSON.pretty_generate` to render the JSON in a readable format. This can be useful for debugging or just taking a look at all available data.

```ruby
<pre>
  <%= JSON.pretty_generate resource.composable_json -%>
</pre>
```

By passing no group in you will get the entire JSON object with all groups.

You can pass in the group name to get just the JSON data for that group:

```ruby
<pre>
  <%= JSON.pretty_generate resource.composable_json(:main) -%>
</pre>
```

### Formatted data

You can use `resource.composable_sections` to get all the data formatted in to a nested hash grouped by sections. By default this will exclude all draft components.

If you would like to include drafts as well, you can use `resource.composable_sections_with_drafts(:main)`  

## Default partial system

Koi will generate some composable partials in `app/views/shared`  
This can be used out of the box by simply dropping the default partial in to your page:

```ruby
<%= render "/shared/composables", sections: resource.composable_sections_with_drafts(:main) %>
```

There are two groups of partials, `composable_sections` and `composable_components`.  

Whenever you define a new section type you can create a section partial with the same name. If there is no partial with the same name as the section type, the default section partial will be rendered with a class on it matching the section type.

Whenever you define a new component type you will need to create a partial with the same name. If there is no partial with the same name a very basic error will be displayed.

### Accessing the component data

Each component partial gets `data` passed to it, this is the data for that component. The data will be made of internal data such as `component_type`, the `id` of the component etc, and also the actual user-entered data. For example if we had a `text`, `size` and `type` field in our component, you could expect data to contain `text`, `size` and `type`.

You can test what data is being sent to the front-end by simply outputing `data` on your page somewhere, or even calling debug on it like so:

```ruby
<%= raw debug(data) %>
```

This will give you something like this:

```ruby
---
component_type: heading
component_draft: false
text: This is some text
size: '2'
type: fancy
```

You can access the data using standard ruby hash syntax: `<%= data["size"] %>`