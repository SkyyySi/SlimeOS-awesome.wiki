![image](https://user-images.githubusercontent.com/53921371/202021765-ee7cbc03-bf4a-49b9-896d-6990b7dd73b3.png)
*The purplish-gray shape with the thick border is an awesome widget*

That's nice, isn't it? This effect uses a trick to make widgets appear *almost* perfectly smooth, while still having awesome be control of the shaping, meaning that you can use any shape. This trick is actually really simple:

```lua
do
    local gears = require("gears")
    local wibox = require("wibox")

    local my_smooth_window = wibox {
        width   = 100,
        height  = 100,
        visible = true,
        --- The bg property on the wibox is not anti-aliased, so we
        --- make the wibox background fully transparent and set it
        --- with a `wibox.container.background` in the widget
        --- instead.
        bg      = gears.color.transparent,
        widget  = {
            --- child widgets go here...
            bg     = "#202020",
            shape  = gears.shape.rounded_rect,
            shape_boder_width = 2,
            shape_boder_color = "#505050"
            widget = wibox.container.background,
        }
    }
end
```

This works because, while the shape of a `wibox` is not smoothed, the shape of a `widget` is. The reason why we can't just smooth the `wibox` itself is because awesome doesn't directly touch the contents of windows - be it a `client` (app) or `wibox`. The non-smooth shape is actually drawn very differently compared to the smooth one - one is using the Xorg shape extension, meaning that this rounding really is the shape of the window, while the other draws an image on a (theoretically) rectangular surface.