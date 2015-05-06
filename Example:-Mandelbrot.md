We liked [mandelbrot-set.com](http://mandelbrot-set.com/) so we thought we'd make it run under `libjsapi` and [gtkmm](http://www.gtkmm.org/en/documentation.shtml) just for kicks.

![A JS generated Mandelbrot running under libjsapi](https://pbs.twimg.com/media/CEVOZlRWAAAt6-w.png:large)

The example consists of `gtkmm` wrapper classes and the JavaScript source to draw the Mandelbrot. It is too complex to list the source here, however if you are brave you will find it 
[here](https://github.com/RipcordSoftware/libjsapi/tree/master/src/testlibjsapi_gtkmm).

DISCLAIMER: The `gtkmm` wrapper classes are examples only, they don't have much error checking so if you use them you are brave/crazy/stupid.