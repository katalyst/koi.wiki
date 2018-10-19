With [the way that field types are translated to react components](https://github.com/katalyst/koi/wiki/Composable%3A-Adding-new-components#field-types) in mind, all you need to do is create a new react component in that format.

Let's say we want to create a field type `my_cool_custom_field_type`

### Create your react component

First, let's create your component, eg. `ComposableFieldMycoolcustomfieldtype.jsx`, ensuring that the name of the javascript class is the same, `ComposableFieldMycoolcustomfieldtype`, eg:

```js
// app/frontend/javascripts/koi/ComposableFieldTypes/ComposableFieldMycoolcustomfieldtype.jsx
export default class ComposableFieldMycoolcustomfieldtype extends React.Component {
}
```

### Add to available types list

Add to the list of field types in `ComposableFieldTypes.jsx`:

```js
// app/frontend/javascripts/koi/ComposableFieldTypes/ComposableFieldTypes.jsx
export {default as ComposableFieldMycoolcustomfieldtype} from "./ComposableFieldMycoolcustomfieldtype";
```

### Use!

Finally, now that the component is created and has been added to the list of available field types, you can now use your field type in your config with, `type: "my_cool_custom_field_type"`

```ruby
# config/initializers/koi/composable_components.rb
module Koi
  module ComposableContent
    COMPONENTS = [{
      name: "My cool component",
      slug: "my_cool_component",
      fields: [{
        label: "A cool field type",
        name: "a_cool_field_type",
        type: "my_cool_custom_field_type",
      }]
    }]
  end
end
```