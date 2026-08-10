# Happy Hare v4 Documentation is [HERE](https://moggieuk.github.io/Happy-Hare-Doc/)
The all new version of Happy Hare (in final beta) has a separate improved website. This wiki is for Happy Hare v3 users.

<p>&nbsp;<p>&nbsp;<p>

# Happy Hare Wiki
<p align="center"><img src="resources/happy_hare_logo.jpg" alt='Happy Hare' width='40%'></p>

#### Page Sections:
- [How to get help](#---how-to-get-help)
- [Organization](#---organization)
- [Common Terms and Abbreviations](#---common-terms-and-abbreviations)
- [Happy Hare General Questions](#---happy-hare-general-questions)
- [Setup and Installation Pages](#---setup-and-installation-pages)

# <img src="resources/wiki.svg" width="8%" align="center">Documentation and walkthrough MMU setup

This wiki serves to provide a logical set of instructions and FAQs to help you delve into the wonderful world of MMU (Multi Material Unit) printing controlled by the extensive software suite Happy Hare.  Note that the term "MMU" is fairly common and understood in the community but the Armored Turtle folks would call it an AFC (Automated Filament Changer). I prefer MMU and although it is also the name of the Prusa product, it is used generically in this wiki to cover all types of changer.

<br clear="all">

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) How to get help

### Look at the troubleshooting page first

There are a few recurring problems with simple solutions and we've tried our best to compile them here:  
[Happy Hare Troubleshooting Guide](Troubleshooting-and-Common-Issues)

### Discord
<a href="Mainsail-Fluidd-Integration"><img src="Mainsail-Fluidd-Integration/Type-P_All_Sensors.png" align="right" alt='UI' width='25%'></a>

Also you should join the [dedicated Happy Hare discord](https://discord.gg/aABQUjkZPk) where there are dedicated channels for each MMU type as well as some of the main extensions.

ERCF users can speak up on the [Carrot Collective Discord](https://discord.gg/9wrCnCgj). There's a lot going on there including forums for ERCF and related sub projects like Jabberwocky and Filamentalist, so be patient and persistent. Don't give up and someone will certainly help you.  Similarly Tradrack users can use the [TradRack General Discord](https://discord.com/channels/641407187004030997/1073213131964293180).

When you ask for help you should be prepared to provide the following information:

- `klippy.log`
- `mmu.log`
- version information (copy output from `MMU_STATUS SHOWCONFIG=1`)
- specific error text (copy and paste out of Mainsail would work)
- a detailed description of what has occurred
- details about what was happening when the error occurred
- detailed pictures of the issue if it is physical in nature

Also, **be respectful**. The team works diligently to advance the hardware and software. Direct messaging them is frowned upon and you'll not be moved to the front of the queue by doing so.

> [!TIP]  
> The easiest way to get logs is to download them through Mainsail. Click the "Machine" tab, then in the dropdown at the top, select "logs". Then look for the chosen log file and RIGHT click and select download.

Alternatively you can use the [Github Issue](https://github.com/moggieuk/Happy-Hare/issues) system although I only tend to look at that on a weekly cadence.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Organization

The Wiki is organized to be as organic in nature as possible. The goal is to help you go step by step from having the MMU hardware built to a fully functioning setup. Since Happy Hare is intended to work for multiple MMUs, please consult the respective resources for hardware sourcing, building, and printed parts requirements.  

Supported MMU types:

- Type A (Linear\_Selector, Shared drive stepper):
  - ERCF v1.1, v2.0, v2.5, v3.0
  - Tradrack v1.0
- Type B (Virtual\_Selector, Individual drive steppers):
  - 3MS v1.0
  - Angry Beaver v1.0
  - Box Turtle v1.0
  - **E**xpandable **M**ulti-material **U**nit (EMU)
  - Night Owl v1.0
  - Quattro Box
- Type A (Rotary\_Selector, Shared drive stepper):
  - 3D Chameleon (with Rotary\_Selector)
- Type A (Servo\_Selector, Shared drive stepper):
  - PicoMMU (with Servo\_Selector)
- Generic/Custom

### General overview of the configuration and setup process:

```mermaid
flowchart LR
 subgraph subB["Installation Steps"]
    direction RL
        B1[/"MMU Type"/]
        B2[/"(MMU Options)"/]
        B3[/"Number of Gates"/]
        B4[/"Control Board Type"/]
        B5[/"Control Board Address"/]
        B6[/"(Selector Touch Operation)"/]
        B7[/"LED Options"/]
        B8[/"(Servo Options)"/]
        B9[/"Clog Detection"/]
        B10[/"Tool Gate Mapping"/]
        B11[/"Finalization"/]
  end
 subgraph subC["Configuration Files"]
    direction LR
        C1[/"/base/mmu.cfg"/]
        C2[/"/base/mmu_hardware.cfg"/]
        C3[/"/base/mmu_macro_vars.cfg"/]
        C4[/"/base/mmu_parameters.cfg"/]
  end
    A["Fully Built MMU"] --> B("Software Installation")
    B ---> C("Configuration Files Setup")
    C --> D("Hardware Calibration")
    D --> E("Slicer Setup")
    E --> F("Final Setup")
    F --> G("Process Tuning") & H("Blobifier") & I("EREC") & J("Customization")
    B --- subB
    C --- subC
```

On the right of the page is an index of pages for each step in the process. Navigate to them for a breakout description of the step and instructions to accomplish each step.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Common Terms and Abbreviations

This is just a list of some common terms that are thrown around the 3D printing community and by Linux geeks. Now, you'll kinda know what they're talking about!

- rpi: Just a short name for [Raspberry Pi](https://en.wikipedia.org/wiki/Raspberry_Pi), which is a single board computer which runs Klipper.
- ssh: This stands for "[Secure Shell](https://en.wikipedia.org/wiki/Secure_Shell)". It's a remote terminal, or a way to access one computer remotely. Basically, using [PuTTY](https://putty.org/) or even [Windows Power Shell](https://learn.microsoft.com/en-us/powershell/scripting/learn/remoting/ssh-remoting-in-powershell?view=powershell-7.4), you can log into the rpi computer and run it as if you were actually plugged in with a keyboard and monitor.
- git: [Git](https://en.wikipedia.org/wiki/Git) is a version control system which helps track changes between computers. For us in the 3D printing community, this means we can keep our local files up to date with the latest files released. Git seems difficult at first, but it makes things so much easier in the long run.
- GitHub: [GitHub](https://en.wikipedia.org/wiki/GitHub) is a development platform which allows users to store, manage revisions, and collaborate. It uses git software and has a web interface.
- alphabetized list: A device which puts different items in a list which is logical for humans to understand. This isn't one of those.
- bash: [Bash](https://en.wikipedia.org/wiki/Bash_(Unix_shell)) is a Linux shell which handles user inputs and translates them from one confusing language (Linux commands) to another far more confusing language (computer machine code). If you want to see which shell you're using, just type `echo $0` at the prompt, and it will likely return `bash`.
- bash script: A file containing a bunch of "scripted" commands, which the shell executes in order.

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Happy Hare General Operation

First, let's take a moment to understand what Happy Hare is and gain a basic understanding of how it works.  

Happy Hare software is modular in nature and works as a "[State Machine](https://en.wikipedia.org/wiki/Finite-state_machine)" in that it manages the state of the MMU and the transitions between states. This means that most parameters can be changed during runtime, or if you will, while in operation.  

If you're not a software and automation expert, you can think of Happy Hare as a browser plugin and Klipper as the browser. Just like Chrome, Edge, et. al. functionality can be expanded with plugins, Happy Hare expands the functionality of Klipper. In the same way that an ad blocker doesn't change how the browser works internally, but filters out annoyances buy __changing the state__ of the data the browser uses, Happy Hare works with Klipper to change the state of the ERCF hardware. That's the basic idea of how Happy Hare works.  

<br>

## ![#f03c15](resources/f03c15.png) ![#c5f015](resources/c5f015.png) ![#1589F0](resources/1589F0.png) Setup and Installation Pages

These are links to the setup and installation pages. They're broken out into individual pages because this one would be longer than a linear algebra lecture otherwise. So, grab a cup of coffee and work your way down the list.
  
### Software installation

[Happy Hare Software Installation](Installation)

### Configuration Files Setup

Here, we'll walk through the configuration files and how the settings affect the performance of the ERCF.  

It's worthwhile to note that there are only a few configuration files that are user editable. You'll notice a whole bunch more files that aren't user editable. The only files we need to worry about are:

- [/base/mmu.cfg](Configuring-mmu.cfg)
- [/base/mmu\_hardware.cfg](Configuring-mmu_hardware.cfg)
- [/base/mmu\_parameters.cfg](Configuring-mmu_parameters.cfg)
- [/base/mmu\_macro\_vars.cfg](Configuring-mmu_macro_vars.cfg)

These files contain all the user editable parameters for the basic MMU setup. Other folders have things for additional addon functionality like the [Blobifier](https://github.com/Dendrowen/Blobifier), [EREC](https://github.com/kevinakasam/ERCF_Filament_Cutter), etc. They'll be part of a different section.