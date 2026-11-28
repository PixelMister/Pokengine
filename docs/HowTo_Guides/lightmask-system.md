# Lightmask System

![A player moving through a dark room. The lit area around them merges with spotlights, but everything else remains dark.](assets/lightmask-overview.gif)

---

## Basic Examples

### Overlay
Sets an overlay that's always on top of the player:
```json
vignette_medium_overlay=sprite(186753/hawthorne-light-mask_overlay2,lm_overlay)
vignette_medium_overlay.glue(0,0)
```

### Cutter (Hole)
Cuts a hole in the overlay at a fixed world position:
```json
sprite(2156/lm_circle_24px,lm)
```

### Activate Day/Night System

Go to Mapbuilder -> Regions -> [Your Region] -> Vars and set `var[lightmask_daynight]=1`.

![A red arrow pointing to the var input section.](assets/lightmask-turn-on-dn.png)

### Testing the Day/Night System

Not ready to commit? Want to see how it looks at various times throughout the day? Use:
```json
&testdn
```
This toggles the day/night system tester on or off.

### Windows
Players can walk in front of "windows" and obstruct the lightmask hole. This only requires the window to use `.color()`:
```json
%random%=sprite(186753/romanti-window-rounded,bottom)
%random%.color()
```

![A player standing in front of a lit-up Poke Center, blocking the light from the lightmask hole.](./assets/lm-windows.png)

---

## Asset Examples

Feel free to take these assets and test them out!

### Overlay
![](assets/lm-overlay.png)

Usage:
```json
%random%=sprite(lm-overlay,lm_overlay)
%random%.glue(0,0)
```

### Cutter
![](assets/lightmask-32px.png)

Usage:
```json
sprite(lightmask-32px,lm)
```

---

💡 **Credit**: The Lightmask system was developed by **Gav**, **Kyledove**, and **JosiahKunz**.