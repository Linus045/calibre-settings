# calibre-settings

My personal Calibre settings for quickly recreating my setup after a fresh install.

## Fresh install setup order

1. Install required plugins.
2. Polish book settings
3. Create custom columns.
4. Configure **Metadata Downloads** settings.
5. Configure **Tools on main Toolbar**.
6. Configure **Saving books to disk** settings.
7. Configure **Sending books to device** settings.


## Installed plugins

- Plugins:
	- Goodreads by Grant Drake
	- EpubSplit by Jim Miller
	- Manage Series by Grant Drake
	- TextDiff by Michael Detambel


## Polish Book

 - Checkboxes:
	 - Embed all referenced fonts
	 - Update metadata in the book files
	 - Update the cover in the book files
	 - Upgrade book internals
 - Save as template "Cleanup"

## Metadata Downloads

- Metadata download sources enabled:
	- Amazon.com    | 1
	- Edelweiss     | 2
	- Goodreads     | 1
	- Google Images | 5
	- Open Library  | 2

- Fields to auto-fill:
	- Authors,
	- Languages
	- Published Date
	- Publisher
	- Series
	- Tags
	- Title
	- REMOVE: Comments and Rating

## Tools on main Toolbar

- Library view toolbar tools:
	- Adds books
	- Edit metadata
	- SEPARATOR
	- Virtual Library
	- Convert Books
	- View
	- SEPARATOR
	- Connect / Share
	- Remove Books
	- Choose Library
	- Save to disk
	- Edit book
	- Preferences
	- TextDiff
	- Manage Series
	- Polish Book
	- Embed metadata
	- Edit ToC
	- EpubSplit
- Device view toolbar tools:
	- Adds books
	- Edit metadata
	- SEPARATOR
	- Virtual Library
	- Convert Books
	- View
	- Send to Device
	- SEPARATOR
	- Location Manager
	- Connect / Share
	- Remove Books
	- Choose Library
	- Save to disk
	- Edit book
	- Preferences
	- TextDiff
	- Manage Series
	- Polish Book
	- Embed metadata
	- Edit ToC
	- EpubSplit

## Custom Columns

- Column lookup name: save_path_with_series
  - Column heading: Save path with series
  - Column type: Column built from other columns
  - Description: -
  - Template: `#Series - {series}/{series_index:0>3s|#| -} {title} - {author}`
- Column lookup name: save_path_without_series
  - Column heading: save_path_without_series
  - Column type: Column built from other columns
  - Description: -
  - Template: `{author:sublist(0,1,&)}/{title} - {author}`

## Saving books to disk settings

- Save template:
```
program:
regex = "^((\d+).?(\d*) \- )?(.*)$";
index = re(field('title'), regex ,"\2");
subindex = re(field('title'), regex ,"\3");
title = re(field('title'), regex ,"\4");

manual_index = '';
if index && subindex then
	manual_index = format_number(index , "{:02d}") & '.' & subindex
fi;

if index && !subindex then
	manual_index = format_number(index , "{:02d}")
fi;

series_index = format_number(field('series_index'), "#{:03d}");
authors = ifempty(' - ' & field('authors'), '');

front = '';
if  manual_index && series_index then
	front = manual_index & ' - '  & series_index & ' - '
fi;

if manual_index && !series_index then
	front = manual_index & ' - '
fi;

if !manual_index && series_index then
	front = series_index & ' - '
fi;
front & title & authors;
```

## Sending books to device settings

- Send template:
```
{series:lookup(.,#save_path_with_series,#save_path_without_series)}
```
Note: See custom columns below for the save path variables.

