# About Some Basic Concepts

## File System

txf basically separates code of framework from code of any application relying on it. This way it is possible to put several applications on a server sharing single installation of txf as a common code base.

    -+ <web folder>
     +-- txf
     +-- app1
     +-- app2

Any application is considered to extend code provided by txf. If you implement a new class or design it may either reside in that application's folder or in folder txf so all applications can use it. The same applies for configuration files and templates.

## Configuration

txf works with configuration files that may be extended arbitrarily. Configuration of a txf application is built from a cascading set of configurations. The common base is given in `txf/config/default/default.xml`. This base may be overloaded by more specific configuration files with some of them being selected explicitly while the default configuration is loaded implicitly. Every application may have its own default configuration either residing in folder `txf` to have a single point of configuration or in separate `config`-folders per application. Such specific configuration files aren't replacing but extending default configuration.

## Scripts

Accessible server-side scripts are put into root folder of every application. A script file in folder `<webroot>/app1/home.php` will be available at URL `http://yourhost.com/app1/home`. Scripts are not to be invoked directly but using some wrapper script selected by rewriting (see configuration of web servers). Thus scripts don't need to bootstrap txf and they don't have to call some final rendering to generate output. This is why the simple "Hello World!" example is actually as simple as this:

    <?php
    namespace de\toxa\txf;
    view::main( "Hello World!" );

Putting script into namespace de\toxa\txf is optional, but simplifies use of txf code. Due to wrapping scripts the runtime has been set up for e.g. autoloading classes already. That's why you may instantly start with using txf library code. In this example the class `view` is used to append some string to some viewport called `main`. After this the script ends which is causing the wrapping code to implicitly invoke output generation mapping content of viewports into regions to be embedded in templates rendering final output. That's why even this simple script isn't rendering plain text, but a well-formed HTML document.

## Micro Templates

txf encourages to use templates for rendering output including structural information. The class `markup` is providing access on templates generating commonly useful HTML fragments.

    <?php
    namespace de\toxa\txf;
    view::main( markup::h1( "Hello World!" ) );
    view::main( markup::bullets( array( "I", "am", "a", "list!" ), "someTypeMarker" ) );

## Templates in General

txf comes with a bunch of templates ready to use. As with configurations and codes any application and any theme may substitute more specific versions of those templates or add new ones to use. Templates are located using a similar fallback system preferring application- and theme-specific templates over common templates of default theme as provided as part of txf. The distributed engine is processing PHP templates.