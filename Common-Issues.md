### :Bignum or :Fixednum deprecation issues while generating devise preventing migrations

This is caused by your system ruby being set to 2.4.0 or higher and the Koi you're generating requiring 2.2.  
Create a `.ruby-version` file with the contents of `2.2.2` and try generating again to resolve this issue.  
You can remove this file after generating or move it in to a top-level projects folder to avoid the issue in the future. 

### Missing seed data - No admins, no initial navigation etc.

For some reason the seed data wasn't populated. This can be resolved by running `rake db:seed`