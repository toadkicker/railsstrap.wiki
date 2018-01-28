You can run following generators to get started with Bootstrap quickly. If your gemfile includes HAML or Slim, the generator will seed the appropriate template format automatically.

Usage:

```
rails g railsstrap:layout [LAYOUT_NAME]
```

Themed (generates Bootstrap compatible scaffold views.) - (Haml and Slim supported)

Usage:

```
rails g railsstrap:themed [MODEL_NAME]
```

Example:
```
    rails g scaffold Post title:string description:text
    rake db:migrate
    rails g railsstrap:themed Posts
```

Notice the plural usage of the resource to generate railssstrap:themed. As always, you must run db:migrate after scaffolding or the gem will throw an exception and quit generation.

# Railsstrap v4
Version 4 integrates into Rails as the default scaffolding tool and this generator is deprecated as described.