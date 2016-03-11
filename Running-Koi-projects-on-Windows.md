Here is a list of common problems and solutions to running Ruby projects on Windows.

Before you get started applying fixes to make projects run on windows, it's worth noting that these are only necessary to get the gems to compile. You can create a branch off of master, apply your fixes, commit them on that branch, run the server, then switch back to master to make any changes. 

### Ruby

The best installer for Ruby/Rails I've found is [railsinstaller](http://railsinstaller.org/en).

### CMake

Unfortunately there's no stand-alone CMake executable and as far as I can tell the only working version of it comes with Visual Studio. Microsoft have released a free Community version of Visual Studio:  
[Visual Studio Community](https://www.visualstudio.com/products/free-developer-offers-vs.aspx)

### Puma

If puma fails to compile when `bundle`ing, it's probably because it can't find ssl.  

To fix, install openssl and then compile the gem specifically:  
`gem install puma -- with-opt-dir=c:\openssl`  

If that works, you can set up a rule for bundler to always use that when compiling Puma:  
`bundle config build.puma --with-opt-dir=c:\openssl`  

### Unicorn / KGIO 

KGIO will not (and according to the developer will never) compile on windows. It's specifically used for unix systems. It's a dependancy of Unicorn which is what a lot of our projects use as the web server. 

As it's specifically for unix, there is no "fix" for this without using a different webserver. 
Open up the `gemfile` and change unicorn to thin:  
`gem 'thin'`  

### TZInfo::DataSourceNotFound

If you get this error during bundle, you just need an extra gem added to your gemfile:  
`gem 'tzinfo-data'`

[Source](https://github.com/tzinfo/tzinfo/wiki/Resolving-TZInfo::DataSourceNotFound-Errors)

### MySQL2 0.3.13

0.3.13 specifically fails to build natively on windows.  
Upgrading to 0.3.20 works fine by going `bundle update mysql2`

### Gems that straight up don't work with windows

* zeus