`Navigator` is an alternative to `Simple Navigation` for building menu-like structures from the `NavItem` tree.

An instance of `Navigator` is essentially view-level representation of a `NavItem`. Like the corresponding `NavItem`, a `Navigator` has `children`, `ancestors`, `descendants`, `url`, `admin_url` and everything else.

While the navigation methods (like `children`) for a `NavItem` are translated into SQL queries by the `awesome_nested_set` plugin, the corresponding methods for a `Navigator` are all memoized. In fact, only one query is used to build the entire `Navigator` tree, which is then used by all menus on the page.

Highlight information is also only calculated once, and is [based on a heuristic](https://github.com/katalyst/koi/blob/feature/v1.0.0/navitex/app/helpers/koi/navigation_helper/navigator.rb#L126) similar to how CSS selector precedence is calculated. In brief:

* If the NavItem `highlights_on` proc matches the current path
