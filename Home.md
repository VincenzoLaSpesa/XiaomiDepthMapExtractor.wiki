Welcome to the XiaomiDepthMapExtractor wiki!

In this document I will try to document what I currently understand about the format Xiaomi uses for saving depth data inside jpeg.
Most of the first hand information I have comes from my phone: a `Xiaomi Redmi Note 9 Pro`.

As the main project this wiki is a work in progress and reflects my current knowledge of the tecnology.
I still don't understand many things and, even worse, I'm not really sure I understood correctly the others.

_This wiki contains sample images, so it's bigger than it seems_

## Index
- [Index](#index)
- [About the cameras](#about-the-cameras)
- [How do get a photo with depth information, with my phone at least](#how-do-get-a-photo-with-depth-information-with-my-phone-at-least)
- [What should we find inside a photo with depthmap?](#what-should-we-find-inside-a-photo-with-depthmap)
- [How does Xiaomi serializes the deptmap?](#how-does-xiaomi-serializes-the-deptmap)
- [The depth format](#the-depth-format)
  - [Format for the main camera, the known one](#format-for-the-main-camera-the-known-one)
  - [Format for the wide camera, the unknown one](#format-for-the-wide-camera-the-unknown-one)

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
This photo is not in the files, use Gatto.jpg for testing.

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

## How does Xiaomi serializes the deptmap?
**Just in my phone i've found 2 different format of depthmap, i currently understand just one of them.**

A photo with depth image contains 3 sub-images inside:

- The photo as jpeg with exif metadata and depth effect applied ( i.e. bokeh simulation), what you see in the gallery of your phone.
- The original image as jpeg
- The actual depthmap

The images are appended as a trailer of the main one.
The depthmap data is stored in a self contained binary put as last trailer.

The main image contain some exif metadata describing the deptmap.
It's possibile to extract it with `exiftool -xmp -b .\Gatto.jpg` ( the output will be quoted)


```xml
  <?xml version='1.0' encoding='UTF-8' standalone='yes' ?>
    <depthmap 
      version="1" focuspoint="1612,1013" blurlevel="35" 
      shinethreshold="5" shinelevel="10" rawlength="8716242" 
      depthlength="393536" mimovie="false" tof="-1" 
      afcode="-1" sceneTag="-1" sceneTagConfidence="-1" 
    />
```
The field **depthlength** is the lenght of the trailed depthmap.

## The depth format

I've currently found 2 different format used by the 2 different hd color camera.

### Format for the main camera, the known one
When the main one is used (the "wide" lens) the deptmap created starts with the string `PMPD`.
The data are sparse and not compressed. I have a Kaitai grammar for it that is the main reference.
You can find the grammar in https://github.com/VincenzoLaSpesa/XiaomiDepthMapExtractor/blob/master/xiaomi_depthmap.ksy.yaml

@TODO describe it 

### Format for the wide camera, the unknown one
When the `ultrawide` lens is used as main camera the format is totally different and it's compressed.
The depth file starts with:

        Hex View  00 01 02 03 04 05 06 07  08 09 0A 0B 0C 0D 0E 0F

        00000000  10 00 FF FF C0 03 00 00  D0 02 00 00 C0 03 00 00  ................
        00000010  00 00 00 00 8C CE D4 18  4B 43 4E 5C ED 79 F2 B4  ........KCN\.y..
        00000020  2F E8 43 C4 82 8B BC 76  BF 2C 8B 93 17 D3 70 34  /.C....v.,....p4
        00000030  D6 55 C9 90 35 A6 41 7D  47 49 BB D1 C9 6D 1F CF  .U..5.A}GI...m..
        00000040  58 74 E4 26 70 26 48 9F  38 84 3C 18 55 71 E6 25  Xt.&p&H.8.<.Uq.%

