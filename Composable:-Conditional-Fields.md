Conditional fields are based on the [sample implementation](https://codesandbox.io/s/lm4p3m92q) by `react-final-forms`

### Config

Fields are marked as conditional when they have a `condition` property.
Condition must have both a `when` and an `is` property.
The `when` value should be the name of another field in your configuration.
The `is` value is going to be the value that you expect the other field to be in order to show the field.

A very basic example:

```ruby
{
  name: "show_hidden_field",
  label: "Show hidden field",
  type: "boolean",
},
{
  name: "hidden_field",
  label: "Hidden Field",
  condition: {
    when: "show_hidden_field",
    is: true,
  },
}
```

### Multiple values

You can match multiple values by simply making `is` an array.

```ruby
condition: {
  when: "show_hidden_field",
  is: ["yes", "absolutely"],
},
```

### Reverse logic

Visible by default, conditionally hidden by adding `reverse: true`

```ruby
condition: {
  when: "hide_hidden_field",
  is: true,
  reverse: true,
}
```