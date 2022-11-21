![full widget](https://user-images.githubusercontent.com/53921371/203115865-32088bb6-e398-4344-b908-3f8bd4eaf2ab.png)

The control center is accessed by clicking on the date-time clock in the bottom right corner. It is split into separate cards.

![media controls](https://user-images.githubusercontent.com/53921371/203116367-44e0dd4d-3924-42a7-a0f4-b54509b5b720.png)

- Pulls the metadata using custom `playerctl`-cli bindings. Using `lgi.Playerctl` yielded incorrect results for me when multiple players were running at the same time.
  

![volume and brightness](https://user-images.githubusercontent.com/53921371/203116440-29182156-4ba2-4755-8df2-eb79ebc1d8dc.png)

![system monitors](https://user-images.githubusercontent.com/53921371/203116514-48d84e10-8520-4602-b6ae-61e1fffa2d14.png)

- From top to bottom:
  
  - A sound meter / volume visualizer; currently broken, probably has something to do with pipewire
    
  - CPU usage
    
  - Battery power remaining
    

![quick settings](https://user-images.githubusercontent.com/53921371/203116252-87e8745e-0603-4f64-9db3-3d3eeaeaaaf9.png)

- Dark mode
  
  - Runs a function defined in the theme (or, in other words, in `beautiful`). This function replaces the reference to `beautiful.color.current`
    
- Focus mode
  
  - Disables non-critical notifications
    
  - Disables gaps
    
  - Disables bar and client shapes
    
- Find text
  
  - Uses `normcap` to scan the screen for text^