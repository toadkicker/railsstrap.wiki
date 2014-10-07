Railsstrap includes a form errors helper which is automatically wired up to rails validations. You get the helper included automatically when using the themed generator:

```
bundle exec rails g Model thing:type
bundle exec rake db:migrate
bundle exec rails g railsstrap:themed Model
```

...where you would replace `Model` with the name of the resource you want to theme with bootstrap's classes. Please note that you must run migrations prior to theming or the theme generator will throw an exception for resource not found.


###Simple Form Integration
[Simple Form](https://github.com/plataformatec/simple_form) can be customized to support bootstrap classes and works well with railsstrap. To configure it, you'll need to use an initializer that controls how simple_form_for outputs its html. An [example initializer](https://github.com/rafaelfranca/simple_form-bootstrap/blob/master/config/initializers/simple_form_bootstrap.rb) can be copied into ```config/initializers/simple_form_bootstrap.rb``` of your rails project.