### `koi.rb`

Koi has some basic configuration settings available in `config/initializers/koi.rb` 
Editing this file will push these configuration settings to koi after a server restart. 

### Menu Items

You can populate the menu with custom links and links to your modules like so:

```ruby
Koi::Menu.items = {
  "Modules" => {
    "Module 1" => "/admin/module_1",
    "Module 2" => "/admin/module_2"
  },
  "Advanced" => {
    "Admins" => "/admin/site_users"
  }
}
```

The menu filter can be turned off with:

```ruby
Koi::Menu.filterable = false
```

The default behaviour of the filter is to search for both the text in the menu item as well as the URL. You can limit it to just the text by using this configuration option:

```ruby
Koi::Menu.filter_urls = false
```

### Priority Menu

*as of 2.3.0*

Create priority links at the top of the screen.  
If `icon` is defined the link will appear as an icon, otherwise it will appear as a text link.  

```ruby
Koi::PriorityMenu.items = [
  {
    label: "View website",
    url: "/",
    icon: "planet_filled",
    icon_opts: { fill: "#2ECC71" }
  },
  {
    label: "Super Heroes",
    url: "/admin/super_heroes"
  }
]
```

### Asset Manager

Asset manager has some global settings under `Koi::KoiAsset` or you can modify the document/image settings specifically with either `Koi::KoiAsset::Document` and ``Koi::KoiAsset::Image``:

```ruby
Koi::KoiAsset.unkown_image = 'koi/application/icon-file-unknown.png'
Koi::KoiAsset.size_limit = 5.megabytes

Koi::KoiAsset::Image.sizes = [
  { width: '200', title: '200 pixels wide' }
]
Koi::KoiAsset::Image.size_limit = 5.megabytes
Koi::KoiAsset::Image.extensions = [:gif, :jpg, :jpeg, :png]
Koi::KoiAsset::Image.mime_types = %w(image/jpg image/jpeg image/png image/gif)

Koi::KoiAsset::Document.size_limit = 10.megabytes
Koi::KoiAsset::Document.extensions = [ :pdf, :doc, :docx, :xls, :xlsx, :ppt, :zip ] + Image.extensions
Koi::KoiAsset::Document.mime_types = %w(application/pdf ... ) + Image.mime_types
Koi::KoiAsset::Document.icons = { 'pdf' => 'koi/application/icon-file-pdf.png' }
```

### Sitemap Settings

The sitemap page has some minor configuration settings.  

You can turn off toggles entirely by using `Koi::Sitemap.toggles`.  
You can specify which nodes are open by default by creating an array of NavItem ids.  
You can make it so that the toggles only open one at a time by using `Koi::Sitemap.one_only`.  

```ruby
Koi::Sitemap.toggles = true
Koi::Sitemap.default_visible = [2,3]
Koi::Sitemap.one_only = false
```

### Caching

You can change the expires time for caching.
By default it's 60 minutes.

Or you can disable caching entirely. 

```ruby
Koi::Caching.enabled = false
Koi::Caching.expires_in = 5.minutes
```