# SPB Extras

This directory contains extra notes, settings and scripts to assist you with with [SPB](https://github.com/henri/spb).

<p align="left">
  <a href="https://github.com/henri/spb/#lock-spb-start-private-browser">
    <img src="https://henri.github.io/spb/SPB_logo_with_text_with_boarder_tranparent_v1.png" width="35%"></a>
</p>

<hr>

  - [start-private-browser.desktop](https://github.com/henri/spb/blob/main/350.extras/start-private-browser.desktop)
    - Example desktop file (for GNU/LINUX) which facilitates starting SPB via your desktop environment
    - This desktop file also allows you to set SPB as the default https/http URL handler ([thanks René](https://github.com/henri/spb/blob/main/800.contributors.md))

<hr>

  - [brave-new.bash](https://github.com/henri/spb/blob/main/350.extras/brave-new.bash)
    - Example script which will create a new brave instance using the ```spb``` command<br>and then proceed with updating [brave components](https://github.com/henri/spb/blob/main/901.notes_browser_specific.md) and then altering various brave settings<br>[browser settings](https://github.com/henri/spb/blob/main/901.notes_browser_specific.md). This is all accomplished via the browsers remote debugging port.
    - Example script supports multiple browsers running multiple browser debugging ports.
    - Easily installed using the command : ```spb --install-brave-new```
    - Create a new Brave instance configured using this script : ```spb-brave-new```

    <br>
    <div align="left">
    <a href="https://github.com/henri/spb/blob/gh-pages/spb-brave-new.gif"><img src="https://github.com/henri/spb/blob/gh-pages/spb-brave-new.gif?raw=true" width="800"></a>
    </div>

    
<hr>

  - [linux_sand_boxing_notes.txt](https://github.com/henri/spb/blob/main/350.extras/linux_sandboxing_notes.txt)
    - Example script offers an alternative option to running the browser via flatpack
    - Example aids with better understanding of LINUX name spaces.
    - Example uses bwrap (AKA Bubble Wrap) to limit browser access to the local file system.
    - Information and examples relating to opening your [SPB](https://github.com/henri/spb) browser instance within a sandboxed filesystem.
    - Useful if you want to run on browser instances on the local system while limiting browser access to a subset of the file system.

<hr>

  - [spb-data-cleanup.bash](https://github.com/henri/spb/blob/main/350.extras/spb-data-cleanup.bash)
    - SPB Cleanup example script. Run this script with cron or your choice of scheduler. <br>This script aims to delete old and unused spb tempoary files.

<hr>
