**Work in progress**

## Component Config

As fields and components can have multiple validations, make sure you define them as arrays in your config:

```ruby
# config/initializers/composable_components.rb

Koi::ComposableContent.register_components [
  {
    name: "My Component",
    slug: "my_component",
    fields: [{
      label: "My field",
      name: "my_field",
      validations: ["required"],
    }]
  },
]
```

## Validation rules

All validations are written in javascript and live in `app/frontend/javascripts/koi/Composable/ComposableValidations.js`
Validation rules should only return a value if they fail validation, this value is then used as the error message.

To create custom validation rules there are two steps:

1. Create your function:

```js
  const isPresent = (props) => {
    if(!props.value) {
      return "Required";
    }
  }
```

2. Add your rule to the validation map

```js
  const validationRules = {
    ...
    "isPresent": isPresent,
  }
```

Now you can use "isPresent" as a validation rule in your component config:

```
  validations: ["isPresent"],
```

## Validation Properties

Your validation rule get the following properties passed to it as the `props` object:

|var|description|
|--|--|
|field|The configuration for the field that has the validation rule on it|
|name|The name of the field with the validation rule, same as `field.name`|
|value|The value for the field with the validation rule, same as `values[name]`|
|fields|The configuration for all the fields|
|values|All the values for the form|

These can be easily accessed using object destructuring:

```js
const { fields, field, name, values, value } = props;
```

Depending on what your rule uses, you may only want to create variables of the things you use, eg:

```js
const { value } = props;
```

Of course you can always access them using the object itself, `props.value`, `props.values` etc.

Using these properties, you can create an assortment of various validation rules:

```js
  const myCustomCheck = (props) => {
    const { fields, field, name, values, value } = props;
    // is value present?
    if(!value) {
      return "This is required";
    }
    // Are there are values at all?
    if(Object.keys(values).length === 0) {
      return "Please fill in at least one field";
    }
    // Is first_name or last_name present?
    if(!values.first_name || !values.last_name) {
      return "Please enter at least one name";
    }
  }
```

## Inherent validation rules

If your field has `required: true` or `fieldAttributes.required = true` it will automatically adopt the `required` validation, which is the same as our example `isPresent` validation above.

## Component validations

Components can be validated as a whole, be careful to only use validation rules that take `values` or `fields` as there is no `value`, `field`, or `name`.

For example:

```js
// Component has at least one filled in field
const anyValues = (props) => {
  let { values } = props;
  if(Object.keys(values).length === 0) {
    return "Please fill in at least one field";
  }
}
```

Add it to your validation map, then assign that validation to your component:

```ruby
# config/initializers/composable_components.rb

Koi::ComposableContent.register_components [
  {
    name: "My Component",
    slug: "my_component",
    validations: ["anyValues"],
    fields: [...]
  },
]
```