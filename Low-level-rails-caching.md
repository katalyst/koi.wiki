## Low level rails caching

#### Why use low level caching, and what should it be used for?

Best use is for an application which shares data across multiple pages, e.g. a list of menu items for a CMS. 

#### Koi CMS Example

```ruby
class NavItem < ActiveRecord::Base
  after_save   :touch_parent
  after_touch  :touch_parent

  # All nav_items related to a starting point
  # gets cached with key tied to the updated_at
  # attribute of the starting point
  def navigation(get_binding=binding())
    @nav_item ||= Rails.cache.fetch("nav_item/#{self.id}-#{self.updated_at}/navigation", expires_in: 7.days) do
      @@binding = get_binding
      children.collect { |c| c.to_hash unless c.is_hidden }.compact.flatten
    end
  end

  private

  # Each nav_item save, update its parent
  # in turn expiring its cache key
  def touch_parent
    parent.touch if parent
  end
end
```

The main method to use low level caching in Rails is [Rails.cache.fetch](http://api.rubyonrails.org/classes/ActiveSupport/Cache/Store.html#method-i-fetch)

There’s something you need to know before you end up in a spiral of frustration. To *bypass caching* in development environment, add this line

```ruby
# config/environments/development.rb:
config.cache_store = :null_store
```

Rails.cache.fetch takes 3 arguments; the cache key, an options hash, and a block. It first tries to read a valid cache record based on the key; if that key exists and hasn’t expired it will return the value from the cache. If it can’t find a valid record it instead takes the return value from the block and stores it in the cache with your specified key.
