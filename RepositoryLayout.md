**The following is not up to date.**

# Repository Layout #
The code is organized in these sub-projects:
  * [Dotify](DotifyAssembly)
  * DotifyDevtools
  * [DotifyDevtoolsGUI](DotifyDevtoolsGUI)
  * DotifyShared
  * DotifyTranslator
  * EpubTools

The most important being [Dotify](DotifyAssembly), DotifyTranslator and DotifyShared.

## OSGi compatible projects ##
A number of projects have been created for the transition to an OSGi compatible structure. Code has been moved from other locations and the build scripts in the original locations have been updated to collect code from the new locations in order to maintain the build of the original jar-files.

The OSGi compatible projects are:
  * [dotify.api](DotifyAPI)
  * [dotify.common](DotifyCommon)
  * [dotify.devtools.gui](DotifyOsgiDevtools)
  * [dotify.formatter.impl](DotifyFormatterImpl)
  * [dotify.hyphenator.impl](DotifyHyphenatorImpl)
  * [dotify.text.impl](DotifyTextImpl)
  * [dotify.translator.impl](DotifyTranslatorImpl)

## Encoding ##
All code is encoded in UTF-8. This is particularly important in translation for two reasons:
  1. different languages require different sets of characters
  1. Unicode braille patterns are used to represent braille