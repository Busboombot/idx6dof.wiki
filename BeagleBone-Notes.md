The TI CHip in the BeagleBone has a PRU -- Programmable Realtime Unit. The BeagleBone runs linux, and the PRU handles real-time interactions. 

There is [PRU Code for Steppers](http://git.mah.priv.at/gitweb?p=emc2-dev.git;a=commit;h=c893ad0ccd7de85c0103b6eb9dba920c5a7ca666).

And a [whole long article about stepping with the PRU](https://www.element14.com/community/community/designcenter/single-board-computers/next-genbeaglebone/blog/2019/07/23/beaglebone-control-stepper-motors-with-pru-part-1-intentions)

Maybe we should just use MachineKit: http://www.machinekit.io/ 

[Example code for using the PRU](https://www.embeddedrelated.com/showarticle/586.php)

[Compilging C code for the PRU](https://www.embeddedrelated.com/showarticle/603.php)

[The PRU Cape](http://www.ti.com/tool/prucape) is a PRU training tool. 

[A List of PRU Projects](http://processors.wiki.ti.com/index.php/PRU_Projects)