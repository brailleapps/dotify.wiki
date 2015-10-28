# Formatter Limitations
The following page aims to keep track of the latest [Dotify formatter](https://github.com/joeha480/dotify/tree/master/dotify.formatter.impl) (dotify.formatter.impl:1.3.0) compared to the latest [OBFL-version](http://files.pef-format.org/drafts/obfl/obfl-specification.html).

The following is currently known not to be supported by the latest released implementation (1.3.0):

* marker-reference scope=volume and scope=document
* the translate attribute
* the orphans and widows attributes
* the text-style attribute outside of header/footers

The following is supported in the latest snapshot version (1.4.0):
* the translate attribute