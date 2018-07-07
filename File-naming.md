_**The content of this page is not yet implemented but is a draft before implementing**_

# Filename format
Things to consider:
 * JAV movies almost always have an ID
 * Western movies most of the time doesn't have a cross site ID (except for physical copies which should have UPC/EAN)
 * Western movies are most of time referenced by title only

## Components
Filenames may contains:
 * ID
 * title
 * original medium (cd, dvd, ...)
 * media count (dvd 1/2, ...)
 * format tags (like resolution, codecs, ...)

## Format
Common name format:
[tags]name[tags]suffix-mediainfo.extension

## ID lookup
ID should be search :
 * inside tags after splitting them.
 * inside name

# Filename processing
The processing flow would be:
1. extract tags (values inside brackets)
2. split name by spaces
3. for each part look for an ID format
3. if no ID is found, use the name (without tags, suffix and mediainfo)