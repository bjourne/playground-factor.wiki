Let's see if I can figure it out.

Tell Factor you want to bootstrap with the given image and with Factor sources at the given path:

    $ /opt/factor2/bin/factor-lang -i=boot.unix-x86.64.image -resource-path=.

Then you get a whole bunch of messages:

    *** Stage 2 early init... done

Runs `factor_vm::prepare_boot_image` 

    Loading resource:basis/bootstrap/stage2.factor
    Loading resource:basis/command-line/command-line.factor
    Loading resource:basis/fry/fry.factor
    ... and so on ...

Factor has loaded and `factor_vm::start_factor` passes execution on to the image's `OBJ_STARTUP_QUOT` quotation.