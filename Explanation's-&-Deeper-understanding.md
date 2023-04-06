# Explanation's & Deeper understanding

### Explanations

#### DataTypes
DataType.STANDARD uses a bit less RAM for caching the Data, but on the other Hand the Data is not sorted, which means, that when writing back to the File it might mess up the arrangement and the sequence(it wont make the file unreadable, just the Style might be messed up).
<br>This Storage type is best suited for Files that are only read from and not wrote to by the program or when storing Data.
<br>
<br>DataType.SORTED on the other hand is internally sorted, which uses a bit mor RAM, but when writing back to the File everything will look the same except for the values that have been changed.
<br>This Storage type is best suited for Files that are also written to by the program but also need to keep their internal structure.

#### ReloadSetting
<br>ReloadSetting.MANUAL means that the FileData will only be reloaded, when you call the forceReload() method.
<br>ReloadSetting.AUTOMATIC means that it will reload the File everytime you access it.
<br>ReloadSetting.INTELLIGENT means that it will only reload when the FileContent has changed since the last access.

#### Defaults
The default Settings for normal Files are ConfigSetting.SKIP_COMMENTS, ReloadSetting.INTELLIGENT and DataType.AUTOMATIC DataType.AUTOMATIC means the way it's stored depends on the ReloadSetting(SKIP_COMMENTS uses STANDARD[non sorted] and PRESERVE_COMMENTS uses SORTED)
For the Config versions the default is ConfigSetting.PRESERVE_COMMENTS.