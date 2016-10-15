Note: this test case works only with Astah Professional.

# Using Terminal:

Set up ASDK:

    % export ASDK_HOME=/Users/marco/dvlp-2016-2/astah-plugin-SDK-1.2
    % export PATH=${PATH}:${ASDK_HOME}/bin
> Terminal should echo commands back.

> ** Note, on OS X, use the export command. Other systems may use the set command.

Go to project folder:

    % cd /Users/marco/dvlp-2016-2/ocularium/simpleocl
    % pwd
> Terminal should echo project folder back.

Build project:

    % astah-build
   
> Maven should echo: 'BUILD SUCCESS' after build command.

Launch Astah:

    % astah-launch

> Maven should echo: 'BUILD SUCCESS' after launch command.

> Astah application window should open up after launch command.


# Using Astah:

Open Warmer & Kleppe Royal and Loyal empty example Astah file:

    Go to Astah Menu

    Select 'File', then select 'Open ...'

    Select and open '/Users/marco/dvlp-2016-2/ocularium/specs/royalloyal/mangan-warmer-kleppe-royal-loyal-chapter-2-empty.asta' file.

Skip reference model update:

    Select Cancel on Select Option dialog

Check plugin installation info:

    Go to Astah Menu

    Select Help | Plugin List...

> Plugins dialog should open, ocularium simpleocl plugin for Astah* should be listed.

> Ocularium simpleocl plugin state should be green.

> Ocularium simpleocl plugin should be enabled (green).

Import constraint file:

    Tool | Ocularium | Import OCL...

> Open file chooser dialog should appear.

Select '/Users/marco/dvlp-2016-2/ocularium/specs/royalloyal/mangan-warmer-kleppe-royal-loyal-chapter-2.asta.ocl.expected' file.

No error dialog must be presented.


Export constraint file:

    Tools | Ocularium | Export OCL...

> Save file chooser dialog should appear.

Select '/Users/marco/dvlp-2016-2/ocularium/specs/royalloyal/mangan-warmer-kleppe-royal-loyal-chapter-2.asta.ocl' file.

> If the file already exists, select replace it.

# Using Terminal:

Check example OCL file content:

    % diff ../specs/royalloyal/mangan-warmer-kleppe-royal-loyal-chapter-2.asta.ocl ../specs/royalloyal/mangan-warmer-kleppe-royal-loyal-chapter-2.asta.ocl.expected

> Terminal will show no message and return prompt, indicating contents are the same.