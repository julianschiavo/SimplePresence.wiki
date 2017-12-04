# WORK IN PROGRESS!

1. Go to the FooBar component "Now Playing Simple"'s site [here](http://skipyrich.com/wiki/Foobar2000:Now_Playing_Simple)
and click "Download". 
2. Unzip the package by extracting it into a folder and find the file named `foo_np_simple.dll`. 
3. Open FooBar2000, go to File -> Preferences and click the Components section on the left. 
4. With this window open, 
drag the "foo_np_simple.dll" file into the installed components window and Foobar will install 
this component. When it is finished installing, the component font should be a solid black color (not greyed out)
and should appear in the list of installed components. Close and re-open Foobar2000.

2. Go to File->Preferences and click the drop down arrow beside Tools on the left and click Now Playing Simple.
This opens up the UI on configuring the component. First, check the "Save to file" option at the top if it isn't
already. In the "..." box, choose your foobar parent folder (where Foobar2000 is installed). If you do not know
where that is, here is how(if you do know where it is you can skip this paragraph block): 

Look for your Foobar2000 shortcut on your desktop, right click it and select "Open File Location". 
This only brings you to the directory where all the shortcuts are installed so you do the same thing again (yes 
you do this twice) with the Foobar2000 icon in this directory and it should bring you right to the root folder where
Foobar2000 is installed with foobar2000.exe in it. Click on the path field at the top to find the path to this directory 
and copy it to your clipboard.

Now that you have your path to the foobar root directory, set it as such but add the suffix 
"\playback.txt" to your path. So it should be "<path to foobar root directory>\playback.txt". 
Next, set encoding to UTF-8; "Log mode", "Delay for (ms)" and "Copy to clipboard" should be left unchecked.
Click the "Events" button and make sure that "On new track", "On pause", "On stop" are all checked and leave
"On every second" unchecked.

3. In the formatting string field, copy and paste this into the field and do not change it: 
```
$if(%isplaying%,
$if(%ispaused%,
paused
,
playing
)
,
stopped
)
$crlf()
%title%
$crlf()
%artist%
$crlf()
%length_seconds% 
$crlf()
%playback_time_seconds%
$crlf()
%filename_ext%
```
When you are done click Ok.

4. Make sure you have foobar2000 open and start playing music. Open your terminal and type
`npm run foobar` to start the Rich Presence integration for Foobar.






--Originally written by Ardia#7038