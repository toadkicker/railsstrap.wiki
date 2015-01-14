Your `Gemfile` should have the following gems included:

```
gem 'less-rails'
gem 'railsstrap'
```

Then run `bundle install` to install the gems you need.

Run the command:

```bundle exec rails g railsstrap:install```

LESS is the default stylesheet processor. You do not need SASS, and some gems may conflict if both are used.

###Opinions

Let's assume you are opinionated and think less kills lightning bugs if you use it. Some folks say that is true, but the folks who wrote less have good test coverage for protecting cute lightning bugs. Anyway, you do have to use less with this project, and I really encourage it over SASS for this particular project. If you don't like that you can still get around using LESS for preprocessing your CSS.

As a special treat, railsstrap compiles all its CSS and JavaScript before releasing. You can include railsstrap.css and railsstrap.js instead. However, this in fact does make for a really unnecessarily large download for your application's users. Plus you lose the ability to customize railsstrap, bootstrap, fontawesome, and more. If killing lightning bugs is your thing, this is how you can do it.