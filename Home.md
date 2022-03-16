# Branch 'youtube'
Add srv3 (the YouTube internal, undocumented subtitle format) export capabitlies.

## How to add a format import/export option to Aegisub.

1. Subclass the class SubtitleFormat.
The name of your child class should be something like SubtitleFormat<the_format_name_or_extension_here>, like for example, `SubtitleFormatSrv3`.  Name your files accordingly: `subtitle_format_srv3.h`/`subtitle_format_srv3.cpp`.

2. Register your new format with in the file 'subtitle_format.cpp'.
- First, add the header file to your new format child class.
- Second, add a pointer to your format in the function `SubtitleFormat::LoadFormats()`.

### Subclassing SubtitleFormat

