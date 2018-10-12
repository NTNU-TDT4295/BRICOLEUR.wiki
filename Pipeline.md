# Pipeline

## Flow Diagram Location

The current pipeline can be found [here](https://www.draw.io/?state=%7B%22ids%22:%5B%221ZQrPSZbdh8QGkOjwFC2E48sRqn07-VtQ%22%5D,%22action%22:%22open%22,%22userId%22:%22106563671478359469352%22%7D#G1ZQrPSZbdh8QGkOjwFC2E48sRqn07-VtQ).

## General Description

The Arducam will sample 120 frames per second, each frame being 320x240 pixels in size. It will send one color channel (8 bits) in parallell directly to the FPGA on each CPU cycle, using three cycle to send one frame. We're using an 8-bit raw RGBA format, which makes a pixel 24 bits in size. The Arducam CPU has a clock speed between 6 and 27 MHz.

When entering the FPGA the bytes will meet the video interface, a Chisel component, that forwards the bytes to a grayscale component, also written in Chisel. This will do a computation on each pixel, and in effect, make them gray.

After the graying operation awaits the gaussian blur accelerator. In addition to the dilation accelerator these two modules are modeled after [this paper](https://ieeexplore.ieee.org/document/6881404) that describes a particular microarchitecture for Stencil computation acceleration. In essence, it reduces the number of external memory fetches to a minimum by using a partitioned reuse buffer, here a number of different FIFO queues.

Both the gaussian blur and dilation operations are identical in architecture, only differing in the way the kernel looks like. After the dilation process the bytes are moved directly to the processor for the last bit of processing in the Python algorithm by use of the DMA.