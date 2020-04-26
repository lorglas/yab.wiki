yab Version 1.7.8 (fixed by lorglas)

new features:
- Textcontrol with/without LABEL
- SPINCONTROL WITH / WITHOUT LABEL
- DROPBOX WITH / WITHOUT LABEL
- Radio / Checkbox with Label and without Label
- ID = MEDIASOUND play \"URL.mp3\"				
- MEDIASOUND STOP ID

old features, reactivate:
- ID= SOUND PLAY \"song with whitespaces.mp3\"
- SOUND STOP ID
- SOUND WAIT ID

bug fixes:
- TEXTURL without duplication on mouseover
- Textcontrol error nummeric characters fixed

not completed:
- Tabview del is working, but today there is a problem to at the old tabview
- DROPBOX MIN Height or Font Height not fixed in YAB Code
- Textcontrol set align right, not fixed, because Haiku Issue
- LOCALIZE doesn't work again due to changes in haiku.

yab Version 1.7.6 (fixed by lorglas and Stippi)
- Graphic error in Transparence fixed
- error in Treebox fixed

yab Version 1.7.5.3
- gcc4 now compiles
- fix system shutdown bug
- remove un-needed BuildFactory files
- add https:// to texturl
- BuildFactory use declared appsig
- yab-IDE use declared appsig, or use filename for appsig


yab Version 1.7.5.2
- use public rgb_color mix_color()

yab Version 1.7.5.1
-add cursor to textedit set command
-add textedit get "countphysicallines"
-fix ran() command
-add small gutter to textedit view

yab Version 1.7.5
-libyab.so --- smaller binaries

yab Version 1.7.4.5 Changes from 1.7.4.1
-use standard flex for BuildFactory
-ATTRIBUTE SET and ATTRIBUTE GET$ re-worked to work better
-open a, "File", "r+"
-TEXTEDIT SET Option$= "align", left/center/right

yab Version 1.7.4.1 Changes from version 1.7
-LOCALIZE doesn't work again due to changes in haiku.
-TEXTCONTROL added more options for set options.

yab Version 1.7 Changes from Version 1.6
- COLUMNBOX updated to Haiku style (thanks Stargater!)
- STATUSBAR didn't follow LAYOUT, fixed now
- RESTORE Label$ allows for dynamic label strings
- various ATTRIBUTE commands
- Localization now works again, see Localizer how it is done
- reorganized localization commands are now: 
LOCALIZE mime$, LOCALIZE STOP, LOCALIZE, TRANSLATE$ and MENU TRANSLATE$
- SUBMENU SET "Remove" now implemented
- yab cleaned up (a bit at least)
- yab IDE cleaned up
- BuildFactory cleaned up
- yab-Commands documentation cleaned up

yab Version 1.6 Changes from Version 1.5
- removed all ZETA and BeOS dependencies
- SPINCONTROL look updated to Haiku style
- CALENDAR look updated to Haiku style and code refactored
- TABVIEW look updated to Haiku style
- TABVIEW now supports bottom tabs (like it did on ZETA)
- Haiku native tooltips are now used; they still suck, but this finally 
resolves the race condition bug (this should also resolve the hanging
BuildFactory, thx to clasqm for reporting)
- using "copy" for an empty selection in TEXTEDIT does not clear the 
clipboard anymore (thx to streakx for reporting)
- Haiku forced a minimum button height, yab does not like force (thx to 
Lelldorin for reporting)
- Title in BOXVIEW is now shown correctly (thx to Lelldorin for reporting)
- Window flags don't reset anymore after calling WINDOW SET (thx to clasqm 
for reporting)

Known problems:
- Tooltips cannot be unset, they cannot change color, they steal focus (fixed on
new Haiku builds), they suck (blame the Haiku team ;))
- Tooltips do not work for all Widgets
- Spincontrol cannot move shift-tab backwards

Other Fixes (1.6):
- Scrolling in the yab IDE works again with new Haiku builds (the bug in Haiku
got fixed, thx to leszek for reporting, thx for zooey for fixing)