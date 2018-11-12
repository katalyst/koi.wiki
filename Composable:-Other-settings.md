## Assorted config options

These can either live in your `koi.rb` file, or in your `composable_components.rb` initializer. Either one works.

### Disable advanced menu

`Koi::ComposableContent.advanced_settings = false`

Not all sites will require the advanced settings options.

Note: If you need to edit advanced settings quickly and can't wait for a code-change and deploy workflow, or you would rather not let the client access these settings, you can use [react dev tools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en) to inspect the composable react component and tick the `showAdvancedSettings` prop.