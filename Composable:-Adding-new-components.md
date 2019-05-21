## Component types

Components can be added in an initializer in eg. `config/initializers/composable_components.rb`

Components are defined as an array of hashes, eg:

```ruby
Koi::ComposableContent.register_components [
  {
    name: "my_component",
    label: "My component",
    fields: [
      {
        label: "Component Text",
        name: "component_text",
        type: "string"
      }
    ],
  }
]
```

At the absolute minimum, a component **must** have a `name` and a `label`.

### Component options

The full list of available options are:

|key|required|type| |
|--|--|--|--|
|slug|required|string|The name as it appears to the user|
|name|required|parameterized string|Required and must be unique, also used to determine which partial to render on the front-end|
|icon|optional|parameterized string|The name of the icon that appears next to the component. All icons need to be passed in to the react component in `_form_field_composable.html.erb`|
|primary|optional|parameterized string|The `name` of the `field` that is used to print a preview of the content of this component in the header of the component|
|fields|optional|array|A list of fields for the component|
|message|optional|string|Introductory message for the component. If there are no fields for the component, it will default to "This component doesn't require configuration"|
|messageType|optional|string|Option to provide alternate styling to the message. Currently only supports "passive" to add a grey background|

### Field options
 
Fields can have the following options:

|key|required|type| |
|--|--|--|--|
|label|required|string|The label of the field as it appears to the user|
|name|required|paramterized string|The `name` used for this input field|
|type|optional|parameterized string|The field type is used to determine which react component is rendered for this field, see field types below. If no type is specified will default to `string`|
|inputType|optional|string|Used for string field types to change the `type` attribute, eg. `inputType: range`|
|hint|optional|string|Hint text for the field|
|placeholder|optional|string|Placeholder in input field, not applicable to all input field types|
|defaultValue|optional|string|The default value for the input field|
|inputData|optional|hash|data attributes on the input field, `{ "foo": "bar" }` will result in `data-foo="bar"`
|wrapperClass|optioanl|string|Custom class for the form field wrapper - this wrapper is around the label, hint, input field etc.|
|className|optional|string|Custom class for the input field|
|data|optional|array, hash|Required for select, checkboxes or radios. Can be either an array of values or an array of objects in the format of `[{ name: "User facing value", value: "value that gets saved" }]`|
|fieldAttributes|optional|hash|html attributes for the input field, eg: `{ required: true }` will result in `required="true"`|
|fields|optional|array of fields|nested list of fields, specifically for the `repeater` field type|

## Field Types

Field types are react components, typically available in `app/frontend/javascripts/koi/ComposableFieldTypes`

Field type definitions are translated from snake case format to lowercase, no spaces, first letter capitalised and `ComposableField` prepended, eg:

```
select => ComposableFieldSelect
rich_text => ComposableFieldRichtext
radio_buttons => ComposableFieldRadiobuttons
text_area => ComposableTextarea
```

Koi comes with these custom field types:  
* `asset` for picking images/documents from the asset manager  
* `colour` for a colour picker (using jquery minicolor)
* `date` for a datepicker (using jquery-ui-datepicker)
* `rich_text` for a CKEditor wysiwyg field


## Usage

Add to your crud config

```ruby
crud.config
  fields composable_data: { type: :composable }
  config :admin do
    form fields: [:title, :composable_data],
         composable: {
           main: [:my_component]
         }
  end
end
```