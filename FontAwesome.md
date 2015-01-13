[FontAwesome](https://github.com/FortAwesome/Font-Awesome/) is included in railsstrap. In order to get rails to serve the font files, you'll need to verify that `bundle exec rails g railsstrap:install` configured rails for you. Below is the changes that the install process automates.

### Rails 3.1+

Open config/application.rb (or config/environments/production.rb)
````
# Enable the asset pipeline
config.assets.enabled = true
config.assets.precompile\s+=\s%w(fontawesome/fonts/fontawesome-webfont.eot fontawesome/fonts/fontawesome-webfont.woff fontawesome/fonts/fontawesome-webfont.ttf fontawesome/fonts/fontawesome-webfont.svg)
```

### Rails 4.0+

Open config/initializers/assets.rb
```
Rails.application.config.assets.precompile += %w( fontawesome/fonts/fontawesome-webfont.eot fontawesome/fonts/fontawesome-webfont.woff fontawesome/fonts/fontawesome-webfont.ttf fontawesome/fonts/fontawesome-webfont.svg )
```


### Import FontAwesome CSS
(all rails versions)

```@import 'fontawesome'```

Alternatively, you can skip doing all of this! Just add 
```
<link href="//maxcdn.bootstrapcdn.com/font-awesome/4.1.0/css/font-awesome.min.css" rel="stylesheet">
``` 

to your layout's `<head>` tag.
