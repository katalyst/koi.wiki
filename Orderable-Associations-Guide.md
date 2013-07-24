This is currently a manual process.

You will need to make sure that the Select2 (should be in later versions of Koi) & [Select2 Orderable](https://github.com/katalyst/grt/blob/feature/journal_paper_researchers_orderable/app/assets/javascripts/select2.sortable.js) javascript libraries are included in the project. You will also need to ensure an ordinal column exists on your joining column, i.e.:

```ruby
add_column :journal_papers_researchers, :ordinal, :integer
```

From there, [check out this commit](https://github.com/katalyst/grt/commit/9d44c083aa562c847f68abe31ddf446bf517ab18) for an idea of what is required to get this working.