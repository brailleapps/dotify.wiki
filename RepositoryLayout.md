# Repository Layout #
All code is encoded in UTF-8. This is particularly important in translation for two reasons:
  1. different languages require different sets of characters
  1. Unicode braille patterns are used to represent braille

## Application ##
The application is assembled in the [Dotify](https://github.com/joeha480/dotify/tree/master/Dotify) sub project.
In addition to gradle dependencies, this sub project still makes use of some jars in the [DotifyShared](https://github.com/joeha480/dotify/tree/master/DotifyShared) sub project.

## OSGi compatible sub projects ##
The OSGi compatible sub projects have lower case names with at least one dot. The OSGi compatible projects are:
  * [dotify.api](https://github.com/joeha480/dotify/tree/master/dotify.api)
  * [dotify.common](https://github.com/joeha480/dotify/tree/master/dotify.common)
  * [dotify.devtools.gui](https://github.com/joeha480/dotify/tree/master/dotify.devtools.gui)
  * [dotify.formatter.impl](https://github.com/joeha480/dotify/tree/master/dotify.formatter.impl)
  * [dotify.hyphenator.impl](https://github.com/joeha480/dotify/tree/master/dotify.hyphenator.impl)
  * [dotify.text.impl](https://github.com/joeha480/dotify/tree/master/dotify.text.impl)
  * [dotify.translator.impl](https://github.com/joeha480/dotify/tree/master/dotify.translator.impl)

## Developer Tools ##
  * [DotifyDevtools](https://github.com/joeha480/dotify/tree/master/DotifyDevtools)
  * [DotifyDevtoolsGUI](https://github.com/joeha480/dotify/tree/master/DotifyDevtoolsGUI)

## Other ##
  * [EpubTools](https://github.com/joeha480/dotify/tree/master/EpubTools)

