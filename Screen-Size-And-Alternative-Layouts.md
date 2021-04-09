# different screen sizes

**Here's how other smallest width values correspond to typical screen sizes:**
* 320dp: a typical phone screen (240x320 ldpi, 320x480 mdpi, 480x800 hdpi, etc).
* 480dp: a large phone screen ~5" (480x800 mdpi).
* 600dp: a 7” tablet (600x1024 mdpi).
* 720dp: a 10” tablet (720x1280 mdpi, 800x1280 mdpi, etc).

Figure provides a more detailed view of how different screen dp widths generally correspond to different screen sizes and orientations.

![Different Screen Sizes](https://developer.android.com/images/screens_support/layout-adaptive-breakpoints_2x.png)

### Create Alternative Layouts

```
res/layout/main_activity.xml                # For handsets
res/layout-land/main_activity.xml           # For handsets in landscape
res/layout-sw600dp/main_activity.xml        # For 7” tablets
res/layout-sw600dp-land/main_activity.xml   # For 7” tablets in landscape
```

## Metrics and Grids 
**Ref Link - [Click Here](https://stuff.mit.edu/afs/sipb/project/android/docs/design/style/metrics-grids.html)**

Devices vary not only in physical size, but also in screen density (DPI). To simplify the way you design for multiple screens, think of each device as falling into a particular size bucket and density bucket. The size buckets are handset (smaller than 600dp) and tablet (larger than or equal 600dp). The density buckets are LDPI, MDPI, HDPI, and XHDPI. Optimize your application's UI by designing alternative layouts for some of the different size buckets, and provide alternative bitmap images for different density buckets.

![Phone And Tablet](https://stuff.mit.edu/afs/sipb/project/android/docs/design/media/metrics_diagram.png)

### 48dp Rhythm

**Touchable UI components are generally laid out along 48dp units.**

![48 dp](https://stuff.mit.edu/afs/sipb/project/android/docs/design/media/metrics_48.png)

### Why 48dp?

On average, 48dp translate to a physical size of about 9mm (with some variability). This is comfortably in the range of recommended target sizes (7-10 mm) for touchscreen objects and users will be able to reliably and accurately target them with their fingers.

If you design your elements to be at least 48dp high and wide you can guarantee that:

* your targets will never be smaller than the minimum recommended target size of 7mm regardless of what screen they are displayed on.
* you strike a good compromise between overall information density on the one hand, and targetability of UI elements on the other.

![48dp View](https://stuff.mit.edu/afs/sipb/project/android/docs/design/media/metrics_closeup.png)

### Mind the gaps

**Spacing between each UI element is 8dp**

![Screen UI](https://stuff.mit.edu/afs/sipb/project/android/docs/design/media/metrics_forms.png)

***

**Follow on Instagram [@Wackycodes](https://www.instagram.com/wackycodes_/)
   Stay Connected Keep Learning :)**


