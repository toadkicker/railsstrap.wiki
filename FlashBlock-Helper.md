After running either the installer or layout generator, the template includes the `bootstrap_flash` method. This works with Rails flash method to display bootstrap-themed alerts. It can be customized with placement options (if [Bootstrap Additions](https://github.com/toadkicker/railsstrap/wiki/Bootstrap-Additions) are included), flash type such as info, danger, warning, or success, and any HTML you want inside of it.

```
default_opts = {
            show_close: true,
            type: :info,
            container_tag: :div,
            animation: 'fade in'
        }
```

Bootstrap provides a fade in/out animation. Railsstrap provides additional animations and exotic placement options as part of bootstrap-additions. 

`&.top, &.top-left, &.top-right, &.bottom, &.bottom-left, &.bottom-right`

You can create your own and use them as well.