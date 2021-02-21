Welcome to the XiaomiDepthMapExtractor wiki!

In this document I will try to document what I currently understand about the format Xiaomi uses for saving depth data inside jpeg.
Most of the first hand information I have comes from my phone: a `Xiaomi Redmi Note 9 Pro`.

As the main project this wiki is a work in progress and reflects my current knowledge of the tecnology.
I still don't understand many things and, even worse, I'm not really sure I understood correctly the others.

## Index
- [Index](#index)
- [About the cameras](#about-the-cameras)
- [How do get a photo with depth information, with my phone at least](#how-do-get-a-photo-with-depth-information-with-my-phone-at-least)
- [What should we find inside a photo with depthmap?](#what-should-we-find-inside-a-photo-with-depthmap)

## About the cameras

All the modern Xiaomi phones share the idea of having multiple color sensor and a single depth one.
The depth sensor is usually a passive one ( there is no light probe)
For the RedmiNote9 the setup is this

The phone has this specifications for the camera:

    64 MP   f/1.9    wide        26mm , 1/1.72", 0.8µm, PDAF
    8 MP    f/2.2    ultrawide   119˚ , 1/4.0", 1.12µm
    5 MP    f/2.4    macro       AF 2-10cm
    2 MP    f/2.4    depth       1.75µm

![](./img/Cameras.jpg)

You can have a depth photo with both the main camera and the UW one.
It is not possible to use it with the macro and, sadly, it's not possible to have the depth data alone.

## How do get a photo with depth information, with my phone at least

The word `depth` is never mentioned in the UI, for creating photo with depth information you have to use the Portrait mode.
When the Potrait mode is enabled a `shutter` ![image](./img/aperture.png ) icon will appear 
and the photo will have depth information.
The shutter icon will be displayed in the gallery too.

![A sample photo and its depthmap](./img/Collage.jpg)
This photo is in the files as Teapot.jpg

If there is not enough information for the depth sensor ( everything is too far away, not enough light, you covered the sensor because you wanted to try) no depth information will be included in the file.
The phone probably uses not just the depth sensor data but also the color data and the information used by the PDAF for the autofocus for improving the depthmap.

It's even possible to estimate the depth with just a single PDAF capable color sensor ( as Google Pixel 2 does https://ai.googleblog.com/2017/10/portrait-mode-on-pixel-2-and-pixel-2-xl.html), the data can be improved even more used machile learning ( as Google Pixel 3 does https://ai.googleblog.com/2018/11/learning-to-predict-depth-on-pixel-3.html).

> Welcome to the new world of software-defined cameras and computational photography!

But, as far as i know, the depth real data are needed for Xiaomi phones.

## What should we find inside a photo with depthmap?

Depth information is used by the phone mostly for beautyfing the photo or for simulating effects like the bokeh.
Usually inside a depth photo we can find:

- The original photo
- The depthmap, already interpolated, smoothed and with the same perspective of the color image.
- The confidence map associated to the depth map
- A filtered photo

How to serialize these component is not a standard. Google Pixel format is probably the best documented one and I will use it as a starting point for understanding the Xiaomi's one.
