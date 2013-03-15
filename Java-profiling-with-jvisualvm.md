Occasionally you may wonder, "Why is my code running so slowly?" No, [it's not because Joshua is written in Java](http://stackoverflow.com/questions/2163411/why-did-java-have-the-reputation-of-being-slow); it's probably because you wrote something inefficiently. We are often asked what tools exist for profiling Joshua, so this page will describe one of them, `jvisualvm`, a free Java memory and CPU profiling tool.

## Starting the profiler

Starting the profiler is as easy as typing

    $ jvisualvm

A graphical window will pop up. In a separate terminal, invoke the Joshua decoder:

    $ cat input.txt | $JOSHUA/bin/joshua-decoder -m 2g -threads 1 -c config -top-n 1 [other options...]


