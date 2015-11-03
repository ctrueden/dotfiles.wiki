These steps are intended to accompany this dotfiles repo for setting up a new developer computer.

## Package manager

The first thing you should do is install a package manager if your OS does not provide it:
* OSX: [homebrew](http://brew.sh/)
* Windows: [apt-cyg](https://github.com/transcode-open/apt-cyg), [chocolatey](https://chocolatey.org/)

* Linux: Aptitude (pre-installed)

## Necessary applications

Next you'll want to install several key components, typically via the package manager (e.g. `brew install git`):
* [git](https://git-scm.com/)
* [git bash-completion](https://github.com/bobthecow/git-flow-completion/wiki/Install-Bash-git-completion)
* java development kits (JDK) - 6, [7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html), [8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [maven](https://maven.apache.org/)
* [myrepos](https://myrepos.branchable.com/)

You should also install an IDE:
* [Eclipse IDE for Java Developers] (http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/mars1)

## Useful applications

There are many additional useful programs you can install to increase productivity:

Clipboard manager
* OSX: [ClipMenu](http://www.clipmenu.com/)
* Linux: [CopyQ](http://sourceforge.net/projects/copyq/)

Background hider (great for screenshots)
* OSX: [Isolator](http://willmore.eu/software/isolator/)

Screen magnifier (great for presentations)
* Linux: [Virtual Magnifying Glass](http://magnifier.sourceforge.net/)

Enhanced terminal
* OSX: [iTerm2](https://www.iterm2.com/)
* Linux: [terminator](http://gnometerminator.blogspot.com/p/introduction.html)
* Windows: [cygwin](https://www.cygwin.com/)
* All: [Zshell](http://www.zsh.org/)

Non-Safari web browser
* OSX: [firefox](http://firefox.com/) or [chrome](https://www.google.com/chrome/)
* Linux: [Chromium](https://www.chromium.org/getting-involved/download-chromium)

[Dropbox](https://www.dropbox.com/) (good for storing private configuration files, such as your SSH keys)

[LibreOffice](https://www.libreoffice.org/)

[Fiji](http://imagej.net/Download) :octopus: 


There are also many useful Eclipse plugins
* [vrapper](http://vrapper.sourceforge.net/home/)
* [memory analyzer](https://eclipse.org/mat/)
* [EditBox](http://editbox.sourceforge.net/) - with [hinerm](https://github.com/hinerm/)'s [Glasbey theme](http://sourceforge.net/p/editbox/discussion/1036090/thread/97d9781a/)

## Set up web accounts
* [GitHub](https://github.com/)
* [ImageJ wiki](http://imagej.net/Welcome)
* Log in to [Gitter](https://gitter.im/)

## Final steps
Clone dotfiles

1. `mkdir ~/code`
1. `cd ~/code/`
1. `git clone https://github.com/ctrueden/dotfiles.git`
1. `git clone https://github.com/ctrueden/ctr-scripts.git`
1. `sh dotfiles/config-links.sh`

Clone code

1. `cd ~/code/`
1. `mr up`
1. `mr up`

(yes, run `mr up` twice. First time fetches all related dotfiles repos. Second time fetches actual source code)

Set up your RSA keys, either:
* Move your existing RSA key (`id_rsa.pub`, `id_rsa`, `config` files) to `~/.ssh/`

or:
* [create a new key and link with GitHub](https://help.github.com/articles/generating-ssh-keys/)
* [create a SSH config file](http://nerderati.com/2011/03/17/simplify-your-life-with-an-ssh-config-file/) for the LOCI servers.
* Copy these files to a private DropBox folder for future use

Set Eclipse conveniences:
* Add `~/code/imagej/imagej/config` [clean-up](http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Freference%2Fpreferences%2Fjava%2Fcodestyle%2Fref-preferences-cleanup.htm) and [formatter](http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Freference%2Fpreferences%2Fjava%2Fcodestyle%2Fref-preferences-formatter.htm) preferences
* Show [whitespace](http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Freference%2Fref-texteditorprefs.htm) - typically just trailing space, ideographic space and tabs.
* Set [`Top Level Elements > Working Sets`](http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Freference%2Fviews%2Fref-view-package-explorer.htm) and create some basic working sets (e.g., `ImageJ`, `Fiji`, `SciJava`, `SCIFIO`)