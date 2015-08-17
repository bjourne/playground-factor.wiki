**Bootstrapping** is the process in which Factor compiles itself. It's kind of tricky because Factor must first compile a compiler with which it then compiles itself. To avoid the chicken-or-the-egg situation a pre-built boot image is required.

### Files Involved

* `basis/cpu/x86/64/bootstrap.factor`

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

`OBJ_STARTUP_QUOT` can be set to any arbitrary Factor code which is very useful for [[deploying|Deployment]] applications. For bootstrapping purposes, it's set to the big quotation in `core/bootstrap/stage1.factor`:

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

Almost all it does is to figure out where the [`basis/bootstrap/stage2.factor`](https://github.com/slavapestov/factor/blob/master/basis/bootstrap/stage2.factor) file is and run it.

### Second Bootstrap Stage

The second bootstrap stage begins with this message:

    Loading resource:basis/bootstrap/stage2.factor

It means that Factor loads the `bootstrap.stage2` vocab.

    Loading resource:basis/command-line/command-line.factor
    Loading resource:basis/fry/fry.factor
    ... and so on ...

The following loading messages are all caused by the vocabs `USING` directive. Then the quotation at the bottom of that file loads all the vocabs that will be part of the resulting image.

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

#### Compiler Bootstrap

    Building with POPCNT support
    Compiling........

The most time intensive part of the bootstrap process is loading and compiling the (optimizing) compiler. See the file `basis/bootstrap/compiler/compiler.factor` to understand how its bootstrap process works. 

#### Common Errors

    ...
    Loading resource:basis/bootstrap/stage2.factor
    Loading resource:basis/stack-checker/alien/alien.factor
    Loading resource:basis/compiler/utilities/utilities.factor
    Loading vocab:bootstrap/bootstrap-error.factor
    Loading resource:basis/debugger/debugger.factor
    Loading resource:basis/source-files/errors/debugger/debugger.factor
    Loading resource:basis/command-line/debugger/debugger.factor
    Loading resource:basis/stack-checker/errors/prettyprint/prettyprint.factor
    (U) Quotation: [ c-to-factor -> ]
        Word: c-to-factor
    (U) Quotation: [
    ...
    ... 2 billion similar lines ...
    resource:basis/windows/windows.factor

    3: USING: alien alien.libraries sequences ;
                               ^
    resource:basis/alien/libraries/libraries.factor
    ...
    resource:basis/stack-checker/alien/alien.factor

    108:     callbacks get [
    110:         callback-destructor boa &dispose callback>>
                                ^
    No word named ÔÇ£callback-destructorÔÇØ found in current vocabulary search path
    The die word was called by the library. Unless you called it yourself,
    you have triggered a bug in Factor. Please report.
    Starting low level debugger...

The solution is to generate a new boot image while making sure that, whatever code that was changed to add `callback-destructor`, is loaded.


### Creating the Bootstrap Image

When you have a running Factor VM you can create a bootstrap image using the `make-my-image` word. It runs the file `resource:/core/bootstrap/stage1.factor` which sets the startup quotation (`OBJ-STARTUP-QUOT`) and a bunch of other special objects for the generated image.

The file `vocab:bootstrap/primitives.factor` is also run as a script to create primitives and other basic runtime structures. 

#### Primitive Generation

Primitives and sub-primitives are setup by `vocab:bootstrap/primitives.factor`. From there, a file in `basis/bootstrap/assembler/*` is run to compile assembler code for special objects for the requested architecture. 
