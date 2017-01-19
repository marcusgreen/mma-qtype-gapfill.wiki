This is the code for the Moodle mobile version of the Gapfill question type, the development  was funded by Sojo University Japan. 

http://www.sojo-u.ac.jp/en/

It requires the latest version of the Gapfill question type and will not work with the version in the Moodle plugins database as of now (January 2017).

Drag and drop questions work as click to select/click to paste, in the same way as the Moodle core questions such as Drag and Drop into text.

It is delivered as a remote addon, meaning when visiting a site with the Mobile app, the plugin will be transparently downloaded and the questiontype will be usable in as part of the mobile app. Remote addons require Moodle 3.1 or later.

I used the following batch file to build it (your folder structure may vary)
<pre>
del ..\www\mdl32\question\type\gapfill\mobile\qtype_gapfill.zip
gulp remoteaddon -o ..\www\mdl32\question\type\gapfill\mobile\qtype_gapfill.zip -p www/addons/qtype/gapfill
</pre>
Because the mobile app depends on Web services it is good to be able to call them from the command line. I created the following batch file under windows to check if my remote addon was enabled.
<pre>
echo .
curl "http://localhost/mdl32/webservice/rest/server.php?moodlewsrestformat=json" --data "wsfunction=tool_mobile_get_plugins_supporting_mobile&wstoken=13700d29e63c597cc4a1a6d560fd78b1"
</pre>

If you are on Windows and don't seem to have curl, the Windows version of git comes with a version.

Note the long hash at the end is copied from a live moodle web session at 

<pre>/admin/settings.php?section=webservicetokens</pre>


How to develop Moodle mobile apps
https://docs.moodle.org/dev/Moodle_Mobile

https://docs.moodle.org/dev/Moodle_Mobile_Developing_a_plugin_tutorial#Set_up_your_development_environment

https://docs.moodle.org/dev/Moodle_Mobile_Remote_add-ons#How_to_create_a_remote_add-on

https://tracker.moodle.org/browse/MDL-49279

https://moodle.org/mod/forum/discuss.php?d=343663