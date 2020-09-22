Part 2: Edit data and compile into the f file
1. Edit Raw Data: edit according to your comment fields. If you need to add or delete a row, right click. To filter by a column, click its field header.
a. DateTime: in GMT at this stage. Altering the time here will allow for the position to update in Part 3.
b. LATITUDE: locked because this will depend on the DateTime field value.
c. LONGITUDE: locked because this will depend on the DateTime field value.
d. ALTITUDE: This field works like a weather/flight code (i.e. value entered will be carried down until changed), but the default is 1000.
e. HEADING: locked because this will depend on the DateTime field value.
f. SPEED: locked because this will depend on the DateTime field value.
The following fields offer dropdown options for what values are allowed. If you enter an erroneous value, the cell will highlight to red.
g. VISIBILITY: number will be carried through until a change occurs.
h. BEAUFORT: number will be carried through until a change occurs.
i. CLOUD_CODE: number will be carried through until a change occurs.
j. GLARE_L: number will be carried through until a change occurs.
k. GLARE_R: number will be carried through until a change occurs.
l. QUALITY_L: letter will be carried through until a change occurs.
m. QUALITY_R: letter will be carried through until a change occurs.
n. EFFORT_COMMENTS: comments here will impact flight/leg types carried through in Part 3 according to the manual. This is looking for language like ‘beg rwmr st, ‘res rwmr’, ‘off watch’, ‘break’, ‘end’, etc. The usual stuff.
o. SIGHTING_NUMBER: These numbers are currently NOT automatically generated. If you need to add a new number, add 0.1 to the previous sighting number.
p. SPCODE: use two letter, lowercase abbreviations. If those don’t exist (bowhead whales, for example), use the capitalized code (BOWH).
q. GROUP_SIZE: Not currently flagged for missing values.
r. CALVES: Not currently checked to make sure it equals or is less than group_size, but it will add code 40 to your behaviors if there is room in B1-B5 and this number is greater than 0.
s. ACTUAL_HEADING: Has limits for allowable entries.
t. OBSERVER: no limits.
u. OBS_POSITION: Has limits for allowable entries.
v. ANGLE: Has limits for allowable entries.
w. CUE: Has limits for allowable entries.
x. B1_FINAL_CODE: No limits
y. B2_FINAL_CODE: No limits
z. B3_FINAL_CODE: No limits
aa. B4_FINAL_CODE: No limits
3
bb. B5_FINAL_CODE: No limits
cc. PHOTOS: Leave blank. Code later will fill this in (see 2e below).
dd. SIGHTING_COMMENTS: Comments here will impact in various places. ‘ap’, ‘fin est’, ‘alt obs’ will alter PSB_LEGSTAGE. ‘s#’ on a circle will exclude it from final count and map in report.
ee. EDIT1: You can enter your initials and edits here that you make.
ff. EDIT2: Leave blank
gg. EDIT3: Leave blank
2. Click “Open Sesame” to make the magic happen.
a. Re-queries position for any time changes.
b. Creates an “effsig_YYMMDD.csv” file which is a file of the edits you made in the above table. This file is written over every time “Open Sesame” is pressed. It’s also the file that is loaded when “Yes” is selected for the “Editted eff/sig files?” option.
c. GPS filter for positions every 8 seconds outside of effort and sighting data.
d. ALTITUDE = Default to 1000 ft Altitude if not specified and filled down.
e. ID_RELIABILITY = 2 or 3 based on ‘psi’ or not.
f. PHOTOS = yes if ‘thru’ present and no if ‘no ph’ present or if nothing was entered for a sighting.
g. ACTUAL_HEADING = calculated from heading of plane and the direction observer calls.
h. Last observed value carried through for the following fields: BEAUFORT, VISIBILTY, CLOUD_CODE, GLARE_L, GLARE_R, QUALITY_L, QUALITY_R
i. Gets rid of rows of data before on watch unless they are sightings.
j. FLIGHT_TYPE = Determined by the presence of the following in the EFFORT_COMMENTS field: beg rwmr, beg mrnm, or beg cs. If none of these strings are present, it will default to what the rest of the survey is (for example, for off watch sightings during rwmr, this will = 20. If you never mention rwmr or and of the other FLIGHT_TYPE codes, this will = NA).
k. LEG_TYPE = Determined by the presence of the following in the EFFORT_COMMENTS field: break, str, st, ha, di, br, ra, fi, cr, tr, ds. If none of these strings are present, = 1.
l. LEG_STAGE = Determined by the presence of the following in the EFFORT_COMMENTS field: off watch, beg , break, res , end. If none of these strings are present, = 0. Will change if != 0 and SIGHTING_COMMENTS contain ‘alt obs’.
m. PSB_LEGSTAGE = Determined by the presence of the following in the EFFORT_COMMENTS field: off watch, beg , break, res , end. If none of these strings are present, = 0. Will change if SIGHTING_COMMENTS contain any of the following: alt obs, ap, fin est.
n. Last observed value carried through for the following fields: FLIGHT_TYPE, LEG_TYPE, LEG_STAGE, PSB_LEGSTAGE. Any changes to LEGSTAGE or PSB_LEGSTAGE due to SIGHTING_COMMENTS is not carried.
o. Off watch lines without sightings or EFFORT_COMMENTS are deleted.
p. Event numbers generated.
q. Species codes translated.
r. Cues translated.
4
s. Behaviors translated.
t. CALVES default to NA if 0 is entered to standardize. Behavior code 40 is added to available behavior code slot if this value is greater than 0. If no available slot, a message will pop up.
u. SST_C column appended to data. = NULL.
v. A map is generated to give you a picture of the survey day to help sleuth out errors. This map includes everything: sightings from the line, aps, sightings of low confidence, and sightings of unknown species.
Things to note:
• If you notice errors here, you have two options. You can either change them in the table below the “Open Sesame” map, OR you can change then up in the raw table. It is a better habit to make changes in the raw table to save those edits in case you need to access them later. At this stage, you can make edits in the raw table and press “Open Sesame” again.
• “Export CSV” will create an f file in the edit folder. Every time you click this, it will overwrite any f_YYMMDD.csv file that already exists from the survey date you are investigating.