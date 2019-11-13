Development environment setup

Download Astah SDK from:

    [http://astah.net/tutorial/plug-ins/plugin_tutorial_en/html/devenv.html](http://astah.net/tutorial/plug-ins/plugin_tutorial_en/html/devenv.html)

Bash commands: 

    $ git clone https://github.com/ocularium/ocularium.git
    $ cd ocularium/
    $ export ASDK_HOME=/c/temp/astah-plugin-SDK-1.5/
    $ export PATH=${PATH}:${ASDK_HOME}/bin
    $ cd simpleocl/
    $ astah-build

Astah does no support Java 11, need to downgrade JDK:

    $ export JAVA_HOME="C:\\Program Files\\Java\\jdk1.8.0_191"

Astah Professional License is expired. Need to open Astah Community manually.
Openning specs/royalloyal and exporting OCL to a file.

In order to test:
    $ astah-mvn test
