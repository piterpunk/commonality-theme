# Commonality for Slackware

CDE, the Common Desktop Environment, was the default desktop for HP-UX,
Solaris, AIX and a few other operating systems. Being build using Motif,
it shares its characteristic loon'n'feel, with very defined decorations
and interactive elements: you can clearly knows what is a button, window
borders and handlers. A stark contrast with the current mainly flat
themes with nothing to indicate the buttons and even with a borderless
design.

The last paragraph makes clear which is my design preference but, while
CDE can be used in Linux (and I use it on some machines), it lacks the
features of modern desktop environments. Which leave us with a tough
choice: or use a nice and clear user interface, or the desktop features
built in the last thirty years.

The [Commonality](https://codeberg.org/Phobian347/Commonality) theme, by
Phob1an, eliminates this hard choice by bringing together both worlds: a
clear inspired CDE/Motif visual and the features of the modern Plasma
Desktop

| | |
|:---:|:---:|
| ![Commonality Theme Screenshot](Commonality_Example_Screenshot.png) | ![CommonalitySol Theme Screenshot](CommonalitySol_Example_Screenshot.png) |
| Commonality Theme Screenshot | CommonalitySol Theme Screenshot |

This Slackbuild packages the default Commonality theme, with all its
glorious yellows, greens and mauves and the CommonalitySol, with its
more sober purples and greys. Being installed as a system theme, they
are show and can be selected at Plasma's System Settings by all users.

To have a more complete Motif visual experience, the Commonality includes 
a Kvantum theme with redefined lists, radio buttons, checkboxes,
scrollbars and other interface elements. To use the them, you need to 
install the [Kvantum Theme Engine](https://github.com/tsujan/kvantum).

The generated package installs and overwrites a few buttons and icons
with ones that looks better IMHO, but if you want the vanilla
Commonality theme, set the `VANILLA` environment var before run the
Slackbuild.

Piter Punk

