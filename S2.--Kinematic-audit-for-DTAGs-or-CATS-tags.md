In some cases you may want to manually go through your detections and audit them. This code chunk exists to let you do that. 

In Step S2a you will load in information for a tag of your choice. You can control which tag record you are looking at by changing the k value at the start of the loop. You could consider making this more automated, but the k value works just fine.

In Step S2b you will get a figure of the dive record (depth, jerk, and roll) and will be able to manually go through and add/remove detected breaths. This function is built on the audit code originally built by Mark Johnson and available in tagtools. The commands for auditing are as follows:

f - Moves forward in time
b - Moves backward in time
s - Moves to the next surfacing
d - Moves to the next dive
c - Selects the current cursor position and add it to the audit as a 0-length event. You will be prompted to enter a comment on the Matlab command window. Enter a 'b' for breath and type return when complete
x - Deletes the audit entry at the cursor position. If there is no audit entry at the cursor, nothing happens. If there is more than one audit entry overlapping the cursor, one will be deleted (the first one encountered in the audit structure).
q - Saves/quits the audit

After you do the audits you can run Step S2c to look at the instantaneous breathing rate across the tag record. This can help to highlight where you may have missed detections/over detected breaths and need to manually correct the detections.