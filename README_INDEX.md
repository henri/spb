<p align="left">
  <a href="https://github.com/henri/spb/#lock-spb-start-private-browser">
    <img src="https://henri.github.io/spb/SPB_logo_with_text_with_boarder_tranparent_v1.png" width="35%"></a>
</p>

# 🏖️ Welcome to SPB
SPB is your **[web browser](https://github.com/henri/spb/blob/main/README.md#sunrise-browser-support)** *[command line](https://en.wikipedia.org/wiki/Command-line_interface)* management interface.

[Harness the power](https://github.com/henri/spb/blob/main/README.md#shield-privacy) of [isolated web sessions](https://github.com/henri/spb/blob/main/README.md#sailboat-what-are-isolated-web-sessions) with SPB. Every time you run [```spb```](https://github.com/henri/spb#fish-shell-wrappers) a new browser instance ([Brave](https://brave.com/) is the default) will be spawned within a [screen](https://www.gnu.org/software/screen/) session. When you close the browser, [SPB will delete all <b>web</b> data](https://github.com/henri/spb/blob/main/README.md#shield-privacy) related to that browser session.

SPB is tightly connected with the [FISH](https://fishshell.com/) shell *(hence all the ocean references)*. When you install SPB a number of [fish functions](https://github.com/henri/spb/blob/main/README.md#fish-shell-wrappers) will be configured. These fish functions are able to assist you with accessing the web from the comfort of your terminal.

The SPB built-in [templating](https://github.com/henri/spb/blob/main/README.md#spb-templating-support) sub-system provides a layer of control over research, testing, development, general web browsing and [much more](https://github.com/henri/spb/blob/main/README.md#raising_hand-why-is-spb-needed). SPB offers the creation and loading of browser templates. Templates are on system isolated browser environments. Loading a template gives you rapid setup of custom browser environments for manual and automated web activities - dive in the water is fine!

# :anchor: SPB Readme : Table of Contents

- [Introduction to SPB](https://github.com/henri/spb/blob/main/README.md#lock--spb-start-private-browser)
- [Summary of the Project](https://github.com/henri/spb/blob/main/README.md#dart-spb-feature-summary)
- [Features](https://github.com/henri/spb/blob/main/README.md#dart-spb-feature-summary)
- [Why SPB?](https://github.com/henri/spb/blob/main/README.md#raising_hand-why-is-spb-needed)
- [Installation](https://github.com/henri/spb/blob/main/README.md#floppy_disk-installation) :floppy_disk: 
- [Usage](https://github.com/henri/spb/blob/main/README.md#bookmark_tabs-usage)
  - [What are Isolated Web Browser Sessions?](https://github.com/henri/spb/blob/main/README.md#sailboat-what-are-isolated-web-sessions)
  - [Usage Examples](https://github.com/henri/spb/blob/main/README.md#star-usage-examples)
  - [Fish Shell Wrappers](https://github.com/henri/spb/blob/main/README.md#fish-shell-wrappers)
  - [Template Sub-System](https://github.com/henri/spb/blob/main/README.md#spb-templating-support)
  - [Configuration File](https://github.com/henri/spb/blob/main/README.md#spb-configuration-file)
- [Operating System Compatability](https://github.com/henri/spb/blob/main/README.md#triangular_flag_on_post-compatibility)
- [Privacy Overview](https://github.com/henri/spb/blob/main/README.md#shield-privacy)
    - [Telemtry and Privacy](https://github.com/henri/spb/blob/main/README.md#shield-telemetry-and-privacy)
    - [DRM and Privacy](https://github.com/henri/spb/blob/main/README.md#drm-and-privacy)
    - [Seucity and Trust](https://github.com/henri/spb/blob/main/README.md#lock-security-and-trust)
    - [Update Automation](https://github.com/henri/spb/blob/main/README.md#arrows_counterclockwise-automate-installation-and-updates)
    - [What are Cookies](https://github.com/henri/spb/blob/main/README.md#cookie-what-are-cookies)
    - [Proxy Settings](https://github.com/henri/spb/blob/main/README.md#proxy-settings)
- [Licencing and Terms of Use](https://github.com/henri/spb/blob/main/README.md#memo-licensing-terms-of-use-and-legal)
- [Disclaimers](https://github.com/henri/spb/blob/main/README.md#warning-disclaimer)
- [Supported Browsers](https://github.com/henri/spb/blob/main/README.md#sunrise-browser-support)
- [Project History](https://github.com/henri/spb/blob/main/README.md#spb-browser-support-history)
- [Frequently Asked Questions](https://github.com/henri/spb/blob/main/FAQ.md)
- [Get Involved](https://github.com/henri/spb/blob/main/README.md#rocket-contributing-to-the-project)
- [Links and External Resources](https://github.com/henri/spb/blob/main/README.md#earth_asia-external-resources)

# ⛵ Smooth Sailing
<br>


<div align="left">

<!-- crazy work around for blink rendering -->

[![bash](https://raw.githubusercontent.com/henri/spb/refs/heads/gh-pages/camo-proxy-bypass-bash.svg)](https://www.gnu.org/software/bash/)
[![](https://raw.githubusercontent.com/henri/spb/refs/heads/gh-pages/camo-proxy-bypass-plus.svg)](https://github.com/henri/spb/blob/main/README.md)
[![curl](https://raw.githubusercontent.com/henri/spb/refs/heads/gh-pages/camo-proxy-bypass-curl.svg)](https://curl.se/)
[![](https://raw.githubusercontent.com/henri/spb/refs/heads/gh-pages/camo-proxy-bypass-plus.svg)](https://github.com/henri/spb/blob/main/README.md)
[![Brave](https://raw.githubusercontent.com/henri/spb/refs/heads/gh-pages/camo-proxy-bypass-brave.svg)](https://brave.com/)
[![](https://raw.githubusercontent.com/henri/spb/refs/heads/gh-pages/camo-proxy-bypass-plus.svg)](https://github.com/henri/spb/blob/main/README.md)
[![GNU screen](https://raw.githubusercontent.com/henri/spb/refs/heads/gh-pages/camo-proxy-bypass-gnuscreen.svg)](https://www.gnu.org/software/screen/)
[![](https://raw.githubusercontent.com/henri/spb/refs/heads/gh-pages/camo-proxy-bypass-plus.svg)](https://github.com/henri/spb/blob/main/README.md)
[![Linux](https://raw.githubusercontent.com/henri/spb/refs/heads/gh-pages/camo-proxy-bypass-gnulinux.svg)](https://kernel.org/)
[![](https://raw.githubusercontent.com/henri/spb/refs/heads/gh-pages/camo-proxy-bypass-plus.svg)](https://github.com/henri/spb/blob/main/README.md)
[![macOS](https://raw.githubusercontent.com/henri/spb/refs/heads/gh-pages/camo-proxy-bypass-macos.svg)](https://www.apple.com/macos)

</div>



<br><br>
