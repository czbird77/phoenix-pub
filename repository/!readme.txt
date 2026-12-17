Phoenix dependecies:
---------------------------
1. Local user must have local admin rights (Phoenix was not tested without them, so there might be unforseen consequences)

2. Oracle client 64-bit must be present

    Option (A) - FULL CLIENT

      Download and install full Oracle Client (min. v19 64-bit).
      Follow instructions provided in the installation procedure.
      Reboot the computer after the installation is complete.

    Option (B) - INSTANT CLIENT

      Oracle Instant Client binaries are provided in addons subfolder:
       - ora21_x64.zip
      Create \ora subfolder in your local Phoenix folder (where phoenix.exe is).
      Download the archive and unpack it into the created \ora subfolder.
      Phoenix will automatically use Oracle client located in \ora subfolder, if there is one.

    NOTES:

      Do not use Oracle Client v11 or older (neither full nor instant).

Tibco JMS support:
---------------------------
Nothing to install - TIBCO.EMS.dll is downloaded by Phoenix Updater together with Phoenix.
.NET Framework 4.7.2 or newer is required (part of current Windows versions).