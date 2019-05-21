With [the way that field types are translated to react components](https://github.com/katalyst/koi/wiki/Composable%3A-Adding-new-components#field-types) in mind, all you need to do is create a new react component in that format.

Let's say we want to create a field type `my_cool_custom_field_type`

### Create your react component

First, let's create your component, eg. `ComposableFieldMycoolcustomfieldtype.jsx`, ensuring that the name of the javascript class is the same, `ComposableFieldMycoolcustomfieldtype`, eg:

```js
// app/frontend/javascripts/koi/KoiComposable/Fields/ComposableFieldMycoolcustomfieldtype
import React from 'react';
import { Field } from 'react-final-form';

export default class ComposableFieldMycoolcustomfieldtype extends React.Component {
  render(){
    <Field
      component="input"
      type={this.props.inputType || "text"}
      {...this.props.helpers.generateFieldAttributes(this.props)}
    />
  }
}
```

Check the [react-final-form](https://github.com/final-form/react-final-form) docs for more info on how to use form field components.

### Add to available types list

Add to your customFormFieldComponents list in KoiComposable:

```js
// app/frontend/javascripts/koi/KoiComposable/KoiComposable.jsx
import ComposableFieldMycoolcustomfieldtype from './Fields/ComposableFieldMycoolcustomfieldtype';

<Composable
  ...
  customFormFieldComponents={{
    ComposableFieldMycoolcustomfieldtype,
  }}
  ...
/>
```

### Use!

Finally, now that the component is created and has been added to the list of available field types, you can now use your field type in your config with, `type: "my_cool_custom_field_type"`

```ruby
# config/initializers/koi/composable_components.rb
Koi::ComposableContent.register_component {
  name: "My cool component",
  slug: "my_cool_component",
  fields: [{
    label: "A cool field type",
    name: "a_cool_field_type",
    type: "my_cool_custom_field_type",
  }]
}
```