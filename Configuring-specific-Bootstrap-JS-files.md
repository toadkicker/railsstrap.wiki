You do not need to include all of bootstrap in your project, and can import individual components as well.
For a complete and up-to-date list of available and up to date importable files, look [here](https://github.com/toadkicker/railsstrap/tree/master/vendor/assets/bower_components/bootstrap/js).

In your ```application.js``` manifest file, simply replace the railsstrap path with the individual components like so:

```
//= require bootstrap/dist/js/bootstrap/affix
//= require bootstrap/dist/js/bootstrap/modal
```

Note that some javascript files depend on others, for example popovers depend on tooltips.js being loaded. Please confirm with bootstrap's documentation to meet the appropriate dependencies. 