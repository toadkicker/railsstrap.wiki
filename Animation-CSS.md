Railsstrap includes over 75 animations for use throughout your application. Combined with LESS, they add no weight to your page. They are built into railsstrap.css however as the static install option provides prebuilt CSS from the LESS files. 

###Usage

In your application.css file, you can require the files:

```
//= require animate/animate
//= require animate/[ANIMATION_NAME]
```

where [ANIMATION_NAME](https://github.com/toadkicker/railsstrap/tree/develop/vendor/assets/stylesheets/animate) is one of the included animations, such as ```animate/bounce/bounce``` for a bounce animation.

or in bootstrap_overrides.less

```
@import 'animate/animate';
@import 'animate/[ANIMATION_NAME]';
```

Then use the css classes as you need: ```'animated [ANIMATION_NAME]'```. The ```animated``` class is used for timing properties. You're free to use any other css class name so long as it includes the appropriate transition timing or other css rules needed for an animation to render as expected.