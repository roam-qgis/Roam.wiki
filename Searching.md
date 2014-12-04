**Roam Version:** 2.3.1

Searching can be enabled for each project using the search plugin that is shipped with Roam.  Search is done as a plugin to allow it to be enable or disabled for each project and as an example of a plugin implementation.

### Enable Search

To enable search add the following lines to your projects `project.config`

```
plugins:
   - search_plugin
```

### Search options 

Add entry named `search` and with a sub entry for each layer and columns to `project.config`.  An example of this is

```
search:
  Pipes:
    columns:
    - assetno
  Pits:
    columns:
    - assetno
    - type
```

You may have as many columns that you need per column.

**Roam Version:** 2.3.1

The search index will be created on each project load and can be rebuilt in the UI if needed.

**Note:** The more columns and rows the longer the index build will take.  This operation doesn't stop the user using Roam in the mean time and is done in the background.   The search box will be disabled until the index is complete. Loading a index for 120,000+ rows with two columns takes around 11 seconds depending on setup and data.

### Searching

Select the `Search` tab on the side bar and type your search query in box.  By default Roam will use a fuzzy search meaning you can search for part of a column name or value to limit your results.

![search](https://github.com/DMS-Aus/Roam/wiki/images/search.png)

Without the column name
![search](https://github.com/DMS-Aus/Roam/wiki/images/search-nofield.png)

Disable fuzzy search to match query exactly. 