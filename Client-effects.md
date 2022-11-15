![no_maximized_clients](https://user-images.githubusercontent.com/53921371/202028048-82c69346-b56f-4d8d-9188-aeea294f76e1.png)

![with_maximized_clients](https://user-images.githubusercontent.com/53921371/202027892-41e27951-b434-4113-acd2-475aee935ec8.png)

To make client effects look nice and fancy without them becoming overly annoying or distracting, I added some tweaks making them more "responsive" to what you're doing. These tweaks consist of two main parts:

## Client-side tweaks

Whenever you maximize a client or enable full screen mode, three things will be done to it:

- The border width will be set to `0`
  
- The shape will be set to `gears.shape.rectange`, effectively disabling the shape
  
- A special property will be added, causing `picom` to (temporarily) disable shadows for that client
  

When you un-maximize the client / disable full screen mode, all of these values will be restored to their *previous* values (not to defaults!).

# Panel tweaks

Because it looks very weird (to me) to have cutout corners in the panel when a client is maximized / full screen, I also added a tweak that, whenever any client's `maximized` or `fullscreen` property, or the currently active tag changes, the bar will loop through each visible client and, if one of them has either a `true` `maximized` or `fullscreen` property, the bar's shape will be set to `gears.shape.rectange`.
