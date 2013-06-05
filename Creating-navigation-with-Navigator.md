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

The `breadcrumbs` method 


Here's an example from [`jdr-v3`](https://github.com/katalyst/jdr-v3/blob/master/app/views/layouts/_menu.html.erb).


## Examples

The full list of projects using `Navigator` as at June 2013 is:

