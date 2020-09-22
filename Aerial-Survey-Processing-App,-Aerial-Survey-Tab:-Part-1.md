# Organizing survey flight files

### 1. Put all raw files in edit_data file for the survey day.
* Select all files (ctrl-a) and right click to rename all files YYMMDD. This will automatically put all files in the following format:
   * One-flight days: [YYMMDD].gps, [YYMMDD].eff, [YYMMDD].sig
   * Multi-flight days: [YYMMDD].gps, [YYMMDD (1)].eff, [YYMMDD (2)].eff, [YYMMDD (1)].sig, [YYMMDD (2).sig, etc.
* You may need to double check that the GPS file doesn’t get named with a “(1)”, otherwise this will throw an error
* You can have as many sig and eff files as you want (in case VOR crashed)
### 2. Editted eff/sig files: “Yes” means you have edits that you have done before and you would like to load in. “No” means this is the first time you are looking at this data or you want to start from scratch with the raw files – your old edits will be overwritten.
### 3. Click “Edit Raw Eff & Sig”

Proceed to [Part 2](https://github.com/leahcrowe/narwss_rwsas_apps/wiki/Aerial-Survey-Processing-App,-Aerial-Survey-Tab:-Part-2): Editting flight data