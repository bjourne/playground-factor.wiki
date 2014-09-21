**Bootstrapping** is the process in which Factor compiles itself. It's kind of tricky because Factor must first compile a compiler with which it then compiles itself. To avoid the chicken-or-the-egg situation a pre-built boot image is required.

### Starting the Bootstrap Process

Tell Factor you want to bootstrap with the given image and with Factor sources at the given path:

    $ /opt/factor2/bin/factor-lang \
        -i=boot.unix-x86.64.image  \
        -resource-path=.

Here `/opt/factor2/bin/factor-lang` is the name and path of the Factor VM. `boot.unix-x86.64.image` is a bootstrap image that you either need to build yourself your download from Factor's official [bootstrap image directory](http://downloads.factorcode.org/images/latest/).

### Bootstrap Preparation

Factor starts execution with `factor_vm::start_factor` which passes control on to `factor_vm::prepare_boot_image` which emits the message:

    *** Stage 2 early init... done

The method does some preparatory work and then starts executing the `OBJ_STARTUP_QUOT` quotation.

### First Bootstrap Stage

`OBJ_STARTUP_QUOT` can be set to any arbitrary Factor code which is very useful for deploying applications. For bootstrapping purposes, it's set to the big quotation in `core/bootstrap/stage1.factor`:


```factor
    [
        f parser-quiet? set-global

        init-resource-path

        "resource:basis/bootstrap/stage2.factor"
        dup exists? [
            run-file
        ] [
            "Cannot find " write write "." print
            "Please move " write image write " into the same directory as the Factor sources," print
            "and try again." print
            1 (exit)
        ] if
    ] %
```

Almost all it does is to figure out where the `basis/bootstrap/stage2.factor` file is and run it.


Factor has loaded and  and after some setup passes execution on to the image's 


Then you get a whole bunch of messages:

    

Runs `factor_vm::prepare_boot_image` 

    Loading resource:basis/bootstrap/stage2.factor
    Loading resource:basis/command-line/command-line.factor
    Loading resource:basis/fry/fry.factor
    ... and so on ...

 `core/bootstrap/stage1.factor` is the file being run to create the startup quotation used in the boot image. The part that looks like this is what will be run during the bootstrap process:


Almost all it does is to figure out where the `basis/bootstrap/stage2.factor` file is and run it. That's what's causing the first loading message:

    Loading resource:basis/bootstrap/stage2.factor

The quotation at the bottom of that file loads all the vocabs that will be part of the resulting image.

```factor
"math compiler threads help io tools ui ui.tools unicode handbook" "include" set-global
"" "exclude" set-global
```
Here the components we want included in the image is declared. In `load-components` each of the components will be loaded which will cause vocabs that it depends on to be loaded too. Each component is loaded by running it's matching bootstrap vocab. For example, to see how `help` is loaded, look at the `basis/bootstrap/help/help.factor` file:

```factor
USING: help help.topics help.syntax help.crossref
help.definitions io io.files kernel namespaces sequences
parser vocabs vocabs.loader vocabs.loader.private accessors assocs ;
IN: bootstrap.help

: load-help ( -- )
    "help.lint" require
    "help.vocabs" require

    t load-help? set-global

    [ dup lookup-vocab [ drop ] [ no-vocab ] if ] require-hook [
        dictionary get values
        [ docs-loaded?>> not ] filter
        [ load-docs ] each
    ] with-variable ;

load-help

```
    Building with POPCNT support
    Compiling........

When the compiler component is loaded, the above messages are printed. 