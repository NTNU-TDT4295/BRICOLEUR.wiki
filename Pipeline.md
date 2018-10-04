# Pipeline

## Flow Diagram Location

The current pipeline can be found [here](https://www.draw.io/?state=%7B%22ids%22:%5B%221ZQrPSZbdh8QGkOjwFC2E48sRqn07-VtQ%22%5D,%22action%22:%22open%22,%22userId%22:%22106563671478359469352%22%7D#G1ZQrPSZbdh8QGkOjwFC2E48sRqn07-VtQ).

## General Description

The Arducam will sample 120 frames per second, each frame being 320x240 pixels in size. It will send one color channel (8 bits) in parallell directly to the FPGA on each CPU cycle, using three cycle to send one frame. We're using an 8-bit raw RGBA format, which makes a pixel 24 bits in size. The Arducam CPU has a clock speed between 6 and 27 MHz, which gives us a number for the data rate between the Arducam and the FPGA:

```
data rate = (320px * 240px * 24 bits) / (8 bits * 10^6) = 0,2304 MBps
```