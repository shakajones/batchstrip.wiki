MKVToolNix is a bundle of 5 tools: [mkvmerge](https://mkvtoolnix.download/doc/mkvmerge.html), [mkvinfo](https://mkvtoolnix.download/doc/mkvinfo.html), [mkvextract](https://mkvtoolnix.download/doc/mkvextract.html), [mkvpropedit](https://mkvtoolnix.download/doc/mkvpropedit.html), and [MKVToolNix GUI](https://mkvtoolnix.download/doc/mkvtoolnix-gui.html). The source files can be found [here](https://gitlab.com/mbunkus/mkvtoolnix), but stable, compiled releases are available on the MKVToolNix [website](https://mkvtoolnix.download/downloads.html).

In brief, here is a list of their surface-level functionality:
- mkvmerge produces .mkv files from a collection of other files
- mkvinfo lists the elements contained within an .mkv file
- mkvextract extracts specific parts from an .mkv file to other file formats
- mkvpropedit edits properties of existing .mkv files, such as tags, default tracks, and chapters

The documentation suggests that mkvpropedit is the most efficient tool for changing the default tracks, but it does not have functionality for removing elements other than attachments (which are files other than tracks, see [Matroska](https://github.com/shakajones/groupstrip/wiki/Matroska)).

The most obvious approach to optimizing a .mkv appears to be to use mkvextract to pull out desired tracks/files/chapters etc, and then use mkvmerge to create new a .mkv from the extracted files. An additional functionality could use mkvinfo to display the contents of the .mkv to the user before processing to allow them to select which media should be preserved in the optimized files.

There appear to be wrappers for MKVToolNix in both [gem](https://rubygems.org/gems/mkv/versions/0.0.2) and [npm](https://www.npmjs.com/package/mkvtools) format, but neither of the most popular examples have been updated in recent history. Writing a new wrapper may be more expedient than attempting to work with these tools, but a good-faith test is still worthwhile.