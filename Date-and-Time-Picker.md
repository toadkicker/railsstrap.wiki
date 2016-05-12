The date and time picker are based on https://github.com/Eonasdan/bootstrap-datetimepicker. Railsstrap includes template helpers for rendering and configuring the libraries. The component is commented out of the rails asset manifest files by default. 

#Setup

Open bootstrap_and_overrides.[less,css] and add this:

LESS:
```@import "datepicker/datepicker.less"```

CSS:
```=require railsstrap.css```

Open application.js and uncomment the appropriate lines. For English, you don't need to include the locale file as it is the default. [lang] is the common two-character language designator, such as es for Spanish.

```
//= require datepicker/datepicker
// Locales for Date and Time Picker
//= require moment/locale/[lang].js
```

#Templating

The date picker comes with two helpers. One to handle the HTML and one to handle the Javascript. An id attribute should be set if you choose to use multiple configurations for the javascript datetimepicker() method.

HTML:
```
date_picker(options = {})
```

Where options can be any of the following hash key/values (defaults shown below):

```
{
        id: 'date_picker',
        wrapper_tag: :div,
        show_input: true,
        input_name: 'date_picker',
        input_tag: :input,
        input_class: 'form-control',
        input_type: 'text',
        wrapper_class: 'input-group date',
        icon_wrapper_tag: :span,
        icon_wrapper_class: 'input-group-addon',
        icon: 'calendar',
        data: { datepicker: true, date_language: 'en' }
}
```

This alone will not render a date picker, you need the javascript as well.

JS:
```
date_picker_javascript(options={})
```

Where options can be any of the following hash key/values (defaults shown below):
```
{
     selector: '[data-datepicker="true"]',
     language: 'en',
     icons: {
       time: 'fa fa-clock-o',
       date: 'fa fa-calendar',
       up:   'fa fa-chevron-up',
       down: 'fa fa-chevron-down'
     }
}
```

The helper accepts any of the supported datepicker options:
```
# pickDate: true,                 //en/disables the date picker
# pickTime: true,                 //en/disables the time picker
# useMinutes: true,               //en/disables the minutes picker
# useSeconds: true,               //en/disables the seconds picker
# useCurrent: true,               //when true, picker will set the value to the current date/time
# minuteStepping:1,               //set the minute stepping
# minDate:`1/1/1900`,               //set a minimum date
# maxDate: ,     //set a maximum date (defaults to today +100 years)
# showToday: true,                 //shows the today indicator
# language:'en',                  //sets language locale
# defaultDate:"",                 //sets a default date, accepts js dates, strings and moment objects
# disabledDates:[],               //an array of dates that cannot be selected
# enabledDates:[],                //an array of dates that can be selected
# icons = {
#     time: 'glyphicon glyphicon-time',
#     date: 'glyphicon glyphicon-calendar',
#     up:   'glyphicon glyphicon-chevron-up',
#     down: 'glyphicon glyphicon-chevron-down'
# }
# useStrict: false,               //use strict when validating dates
# sideBySide: false,              //show the date and time picker side by side
# daysOfWeekDisabled:[]          //for example use daysOfWeekDisabled: [0,6] to disable weekends
```
Put this tag toward the bottom of your page for performance reasons.

###Getting fancy with animations

Any of the 75+ animations can be used to show the popover the date picker renders.

In your application.css add:

//= require animate/animate
//= require animate/[ANIMATION_NAME](https://github.com/toadkicker/railsstrap/tree/develop/vendor/assets/stylesheets/animate)

Then pass in the css class to the html helper:
```
date_picker class: 'animated flipInX'