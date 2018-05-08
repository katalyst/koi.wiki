## Generating Model-specific Settings

You can create settings for your model by using the following code in the view:

```ruby
<%= raw MyModel.setting("Setting Name", "<p>The default value of this setting.</p>", field_type: "rich_text") %>
```

### Roles

By default, settings will be generated so that only the Superadmin can see them.  
You can create Admin-accessible settings by specifying the role:

```ruby
<%= raw MyModel.setting("Setting Name", "<p>The default value of this setting.</p>", role: "Admin", field_type: "rich_text") %>
```

### Grouping

By default all settings will appear in the "General" group.  
You can change the group that the setting appears in by specifying the group:

```ruby
<%= raw MyModel.setting("Setting Name", "<p>The default value of this setting.</p>", group: "Calculator Settings", role: "Admin", field_type: "rich_text") %>
```

## Generating Site-wide Settings  

Site Settings doesn't have an as-nice method for generating settings but you can add them by using this code in your view:

```ruby
<%= Translation.find_by_key('site.your_setting_name').try(:value) -%>
```

## SEO Settings

SEO settings will be exposed in your application as `seo("setting_name")`.

Here is an example of implementing SEO settings on the front-end:
[app/layouts/_seo.html.erb](https://github.com/katalyst/ornament/blob/master/lib/generators/ornament/templates/app/views/layouts/_seo.html.erb)

**NOTE:** The default mailer generator for Koi does not include the `locale` option in the generated `thankyou` page, so it may not generate the setting in the admin interface (is it due to no default locale being set?). If it doesn't show up, adding `locale: 'en'` to the parameters seems to fix the issue.
