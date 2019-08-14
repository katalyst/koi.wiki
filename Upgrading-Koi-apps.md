The following provides some guidelines for upgrading gems and apps when using Koi.

# General procedure

1. Add `drg` gem and run `rake drg:pin:patch` to pin all your application gems to the version specified in `Gemfile.lock`.
2. Add explicit requirements for unpinned Koi gems (see below).
3. Run `bundle update`
4. (Optional) re-pin dependencies to the latest patch by re-running the rake task in step 1.

# Koi v2

The following gems are not pinned in `koi.gemspec` and need to be added explicitly to the application when upgrading (versions should be available in `Gemfile.lock`):

* SimpleForm should be pinned to "~> 3.2.1" (4.x changes the generated structure slightly).
* Kaminari should be pinned at "~> 0.16.3" (will upgrade to 1.x otherwise which has breaking API changes).

Koi itself should use the appropriate "v2.x" tag. Likewise Ornament should use the appropriate "v1.6.x" tag.

If upgrading to Ruby 2.5+, there are some other dependencies which need to be addressed.

* Devise should use the `3-stable` branch on GitHub due to a breaking change in how Ruby handles inline blocks. There is no official patch for Devise 3.x with this. (`gem "devise", github: "plataformatec/devise", branch: "3-stable"`)
* SitemapGenerator should be updated to version 6.0.2 due to the removal of `psych` from the core Ruby implementation. Major version bump here has no known side-effects.

# Koi v3

The patch from Koi 3.0.0 to 3.0.1 introduces composable content. While this may not break existing structures, it is worth being aware of.