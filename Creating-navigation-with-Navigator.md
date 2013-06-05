All Koi links in this document reference the `navitex` branch of Koi, which (hopefully) will be merged into Koi soon. Bear that in mind if you find broken links, or better still update them!

## Introduction

`Navigator` is an alternative to `Simple Navigation` for building menu-like structures from the `NavItem` tree.

An instance of `Navigator` is essentially view-level representation of a `NavItem`. Like the corresponding `NavItem`, a `Navigator` has `children`, `ancestors`, `descendants`, `url`, `admin_url` and everything else.

While the navigation methods (like `children`) for a `NavItem` are translated into SQL queries by the `awesome_nested_set` plugin, the corresponding methods for a `Navigator` are all memoized. In fact, only one query is used to build the entire `Navigator` tree, which is then used by all menus on the page.

## Highlighting

Highlight information is also only calculated once, and is [based on a heuristic](https://github.com/katalyst/koi/blob/feature/v1.0.0/navitex/app/helpers/koi/navigation_helper/navigator.rb#L126) similar to how CSS selector precedence is calculated. Effectively:

* If the `highlights_on` `proc` matches the `request.fullpath` (with params), add [1, 0, 0, 0]
* If the `url` matches the `request.fullpath` (with params), add [0, 1, 0, 0]
* If the `url` matches the `request.path` (without params), add [0, 0, 1, 0]
* If the `url` is a prefix for the `request.path` (without params), add [0, 0, 0, url.length]

Note that with the prefix match, a longer match will score higher than a shorter prefix match.

The method to check whether a `Navigator` node is highlighted is [`is_path_highlighted?`](https://github.com/katalyst/koi/blob/feature/v1.0.0/navitex/app/helpers/koi/navigation_helper/navigator.rb#L126) (aliased as `on?`. Here's how it works:

* You can imagine that there might be many nodes in the tree with varying degrees of highlight based on the heuristic above
* The nodes we are interested in correspond to the highest score in the tree
* The `path_highlight` of any node is defined as the highest score of `self_and_descendants`
* The `root.path_highlight` then represents the highest score for the whole tree
* So we want to highlight anything with the same score as `root.path_highlight`

## Visibility

The other functionality that Navigator provides is a way to determine the visiblity of a node. It's all wrapped up in the [`is_visible?`](https://github.com/katalyst/koi/blob/feature/v1.0.0/navitex/app/helpers/koi/navigation_helper/navigator.rb#L164) method, which combines the supplied `if` and `unless` procs, and `is_mobile` field from `NavItem`.

All of the navigator methods like `children` and `ancestors` have `visible_` counterparts, which simply restrict the selection accordingly:

    visible_children              => children.select &:is_visible?
    self_and_visible_children     => [self] + visible_children
    visible_ancestors             => ancestors.drop_while &:is_hidden?
    visible_ancestors_and_self    => visible_ancestors + [self]
    visible_descendants           => descendants.select &:is_visible?
    self_and_visible_descendants  => [self] + visible_descendants

Note the differing interpretations of `visible`, e.g. invisible ancestors are dropped.

Also note that ancestors are returned root first, with `visible_ancestors_and_self` running from the visible `root` to `self`.

## View building

The relevant view methods belong in Koi's [navigation_helper.rb](https://github.com/katalyst/koi/blob/feature/v1.0.0/navitex/app/helpers/koi/navigation_helper.rb).

The `breadcrumb` method returns the maximally highlighted `Navigator` in the tree. This is our current position in the sitemap.

The `breadcrumbs` method returns an array of `Navigators` representing the path leading up to the current `breadcrumb`, starting with the (closest visible) root.

The `nav` method can return any `Navigator` by `NavItem` `id` or `key`. Will also wrap a `NavItem` object in a `Navigator`.

From any one of these starting points, the navigation methods can be used to "walk" around the tree. From there, the helper methods `link_to` and `content_tag` can be used to render individual `Navigators`.

### LinkTo

The `link_to` method is the same as the Rails default, except title and url are provided by the `Navigator`:

    <%= nav.link_to class: 'foo' %>
    <!-- equivalent to: -->
    <%= link_to nav.title, nav.url, class: 'foo' %>

We can also define conditional options based on e.g. whether the `Navigator` is highlighted. Any `Hash` passed to `link_to` where the property name ends in either `?` or `!` can be used. For example:

* If we have `on?: { class: 'bar' }` and `nav.on?` returns `true`, the default class is appended with 'bar'.

* If we have `on!: { class: 'bar' }` and `nav.on?` returns `true`, the default class is replaced with 'bar'.

In HTML:

    <%= nav.link_to class: 'foo', on?: { class: 'bar' } %>
    <!-- if nav.on? -->
    <%= link_to nav.title, nav.url, class: 'foo bar' %>

    <%= nav.link_to class: 'foo', on!: { class: 'bar' } %>
    <!-- if nav.on? -->
    <%= link_to nav.title, nav.url, class: 'bar' %>

Note that it doesn't have to be `on`, but can be any query method defined in `Navigator`, like `is_mobile?`, `is_hidden?`, etc.

Here's an example from [`jdr-v3`](https://github.com/katalyst/jdr-v3/blob/master/app/views/layouts/_menu.html.erb):

    <% first, second = breadcrumbs %>
    
    <ul class="menu unmarked-list span-65px">
    
      <% first.children.each do |nav| %>
        <li><%= nav.link_to class: "color-grey", on!: { class: "color-white" } %></li>
      <% end %>
    </ul>
    
    <% if second %>
      <% second.children.take(12).each_slice(6) do |slice| %>
  
        <ul class="menu unmarked-list span-100px">
          <% slice.each do |nav| %>
            <li><%= nav.link_to class: "color-grey", on!: { class: "color-white" } %></li>
          <% end %>
        </ul>
  
      <% end %>
    <% end %>

### ContentTag

The `content_tag` method behaves like `link_to` with regards to options, although there is no default `url` and `title`.

It's useful for decorating `<li>` tags based on highlight, as seen in [this example from `sap-v3`](https://github.com/katalyst/sap-v3/blob/master/app/views/layouts/sap.html.erb#L20).

## Examples

The full list of projects using `Navigator` as at June 2013 is:

* [ait-v2](https://github.com/katalyst/ait-v2/blob/master/app/views/layouts/_header_menu.html.erb#L98)

* [bio-v2](https://github.com/katalyst/bio-v2/blob/master/app/views/layouts/bioinnovation.html.erb#L96)

* [bsa-v3](https://github.com/katalyst/bsa-v3/blob/master/app/views/layouts/shared.html.erb#L13)

* [chs-v2](https://github.com/katalyst/chs-v2/blob/master/app/views/layouts/_header.html.erb#L8)

* [gro-v2](https://github.com/katalyst/gro-v2/blob/master/app/views/layouts/global.html.erb#L47)

* [jdr-v3](https://github.com/katalyst/jdr-v3/blob/master/app/views/layouts/_menu.html.erb#L3)

* [sap-v3](https://github.com/katalyst/sap-v3/blob/master/app/views/layouts/sap.html.erb#L20)

* [wom-v3](https://github.com/katalyst/wom-v3/blob/master/app/views/layouts/application.html.erb#L12)