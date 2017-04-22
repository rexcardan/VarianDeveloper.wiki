# Scripting the Varian DB Daemon with ESAPI + DCMTK

Author: [Wayne Keranen](mailto:eclipsedeveloper@varian.com)

_Disclaimer:  I’m an employee of Varian Medical Systems. The views in this post are my own, and do not necessarily represent the views of Varian._

## Introduction

Varian’s DICOM connectivity solutions since version 8.9 provide access to the majority of the DICOM-RT information that is stored in the Aria database.  This is not well known, however, given that the connectivity is explained in the code of [DICOM Conformance Statements](http://www.varian.com/us/oncology/services_and_support/resources/dicom_statements.html). 

The purpose of this post is to help researchers extract standard DICOM radiotherapy data programmatically from the Varian system.  This article demonstrates how one can use the Eclipse Scripting API (ESAPI) together with the open-source package [DCMTK](http://dicom.offis.de/dcmtk.php.en) to script Varian’s DB Daemon to extract an RT Plan, its associated RT Structure Set and CT Image Series, and the calculated dose for the RT Plan. 

The system set up to demonstrate Varian’s DICOM connectivity is shown below in Figure 1.  The VMS DB Daemon is configured so it can be remotely controlled by the DCMTK package to send DICOM objects via C-MOVE to the VMS File Daemon.  The VMS File Daemon then dumps those objects as DICOM files to a configured Windows location.  This demonstration would not have required the VMS File Daemon, but including it has the added bonus that it demonstrates how one could remotely control the VMS DB Daemon to send DICOM objects to any DICOM system; be it an [RT PACS](http://www.varian.com/us/oncology/imaging_solutions/oncoview/), or other software that supports DICOM networking operations.

[![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795098 "image")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795097)

_Figure 1 : Configured DICOM System Diagram_

## Configuring the System

### 1\. Install the DB Daemon

Ask your local Varian service rep to install the Varian DICOM DB Daemon for you on a server you have access to, or the local workstation you are working on.  The DB Daemon is normally set up on a server, but doesn’t have to be.  The computer it runs on should be a Varian client computer that is connected to the Aria database.  Once this has been installed, you should see the menu items show below in Figure 2 available on the computer it was installed on.

[![image_thumb1](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795100 "image_thumb1")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795099)

_Figure 2: Varian DICOM Assets Installed_

### 2\. Install DCMTK

Download and install [DCMTK](http://dicom.offis.de/dcmtk.php.en).  The install for Windows 7 seems to consist of unpacking a zip file to a directory.  For this article DCMTK was unpacked to _**C:\variandeveloper\tools\dcmtk-3.6.0-win32-i386**_.

### 3\. Configure the DB Daemon

The Varian DB Daemon must know of and trust all of the players involved in the DICOM transaction.   Here we configure the AE Titles (Application Entity Titles: DICOM jargon) used in the system. These AE Titles are completely arbitrary and could be any string, but they must match in the correct ways in all of the configuration here or the system will not work.  For this article, AE Titles are configured as shown in Table 1.

<table border="0" width="400" cellspacing="0" cellpadding="2">

<tbody>

<tr>

<td valign="top" width="200">**Software**</td>

<td valign="top" width="200">**AE Title**</td>

</tr>

<tr>

<td valign="top" width="200">DICOM DB Daemon</td>

<td valign="top" width="200">“VMSDBD1”</td>

</tr>

<tr>

<td valign="top" width="200">DCMTK</td>

<td valign="top" width="200">“DCMTK”</td>

</tr>

<tr>

<td valign="top" width="200">VMS File Daemon</td>

<td valign="top" width="200">“VMSFD”</td>

</tr>

</tbody>

</table>

_Table 1: Configured DICOM AE Titles_

Note: This configuration was done with version 13 of the Varian DICOM Daemon Service Configuration Wizard.  When configuring earlier versions, the dialogs may not look exactly the same.

To start, click the “DB Daemon Configuration” as shown in the menu in Figure 2 above.  The dialog shown below appears.

[![image_thumb37](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795102 "image_thumb37")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795101)

_Figure 3: DICOM DB Daemon Config Step 1_

Click the “Add New Service” button.

Fill in the AE Title and Port as shown in Figure 4, then click Next.

[![image_thumb38](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795104 "image_thumb38")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795103)

_Figure 4: DICOM DB Daemon Config Step 2_

Configure as shown in Figure 5, then click next.

[![image_thumb39](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795106 "image_thumb39")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795105)

_Figure 5: DICOM DB Daemon Config Step 3_

In the screen that follows, click the Add button to add the AE title information for DCMTK as shown in Figure 6 below.  The port is arbitrary but it needs to match throughout the system.

[![image_thumb40](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795108 "image_thumb40")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795107)

_Figure 6: DICOM DB Daemon Config Step 4_

Click the Add button again to add the AE title information for VMS File Daemon as shown in Figure 7 below.  The port is arbitrary but it needs to match throughout the system.

[![image_thumb41](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795110 "image_thumb41")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795109)

_Figure 7: DICOM DB Daemon Config Step 5_

When done configuring AE titles (Figure 8) click Next.  In this article, the DB Daemon, the File Daemon, and the DCMTK package are all installed on the same computer so the IP addresses are all the same.  This is not the usual case, normally the daemons are installed on a server.

[![image_thumb42](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795112 "image_thumb42")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795111)

_Figure 8: Done Configuring Trusted AE Titles_

Configure the service control aspects as you wish and click Finish. The VMS DB Daemon should start running as a service.

[![image_thumb43](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795114 "image_thumb43")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795113)

_Figure 9: Service control options_

### 4\. Configure the File Daemon

The Varian File Daemon must also know of and trust all of the players involved in the DICOM transaction.  From Table 1 we will use the AE Title of “VMSFD”.

To start, click the “File Daemon Configuration” as shown in the menu in Figure 2 above.  The dialog shown in Figure 3 above appears.  Click the “Add New Service” button, then fill in the AE Title and port as shown below in Figure 10\. Both the AE Title and port are arbitrary, but must match the values given in Figure 7 above, and the port must be a tcp/ip network port that’s not already in use in your system.

[![image_thumb44](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795116 "image_thumb44")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795115)

_Figure 10: File Daemon Config Step 2_

Configure the directory where DICOM files will be dumped, then click Next.

[![image_thumb45](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795118 "image_thumb45")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795117)

_Figure 10: File Daemon Config Step 3_

In the screen that follows, click the Add button to add the AE title information for DCMTK as shown in Figure 6 above.  Use the same exact information used to configure the DB Daemon.

Click the Add button again to add the AE Title information for the DB Daemon as shown in Figure 11 below.

[![image_thumb46](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795120 "image_thumb46")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795119)

_Figure 11: File Daemon Config Step 5_

When done configuring AE titles (Figure 12) click Next.  In this article, the DB Daemon, the File Daemon, and the DCMTK package are all installed on the same computer so the IP addresses are all the same.  This is not the usual case, normally the daemons are installed on a server.

[![image_thumb47](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795122 "image_thumb47")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795121)

_Figure 12: Done Configuring Trusted AE Titles for File Daemon_

Configure the service control aspects as you wish and click Finish. The VMS File Daemon should start running as a service.

[![image_thumb50](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795124 "image_thumb50")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795123)

_Figure 13: Service control options_

Open the windows service manager (Administrative Services/Services menu item in Windows 7) and verify that both services are installed and running.

[![image_thumb53](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795126 "image_thumb53")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795125)

_Figure 14: DICOM Daemons are installed and running as Windows Services_

## Scripting Eclipse to Script DICOM

DICOM Query / Retrieve network operations could be used to find the DICOM UIDs necessary to move the package of Plan, Structure Set, CT Image, and Dose files.  Building the right query can be quite challenging for the DICOM novice however, so we simplify that step here by using the Eclipse Scripting API to get the DICOM UIDs needed.

Download the project “GetDicomCollection” from this site, tweak the parameters in file GetDicomCollection.cs to match your configured environment.

<pre class="csharpcode">    <span class="kwrd">public</span> <span class="kwrd">const</span> <span class="kwrd">string</span> DCMTK_BIN_PATH= <span class="str">@"C:\variandeveloper\tools\dcmtk-3.6.0-win32-i386\bin"</span>; <span class="rem">// path to DCMTK binaries</span>
    <span class="kwrd">public</span> <span class="kwrd">const</span> <span class="kwrd">string</span> AET = <span class="str">@"DCMTK"</span>;                 <span class="rem">// local AE title</span>
    <span class="kwrd">public</span> <span class="kwrd">const</span> <span class="kwrd">string</span> AEC = <span class="str">@"VMSDBD1"</span>;               <span class="rem">// AE title of VMS DB Daemon</span>
    <span class="kwrd">public</span> <span class="kwrd">const</span> <span class="kwrd">string</span> AEM = <span class="str">@"VMSFD"</span>;                 <span class="rem">// AE title of VMS File Daemon</span>
    <span class="kwrd">public</span> <span class="kwrd">const</span> <span class="kwrd">string</span> IP_PORT = <span class="str">@" 192.168.15.1 5678"</span>;<span class="rem">// IP address of server hosting the DB Daemon, port daemon is listening to</span>
    <span class="kwrd">public</span> <span class="kwrd">const</span> <span class="kwrd">string</span> CMD_FILE_FMT = <span class="str">@"{0}\move-{1}({2})-{3}.cmd"</span>;

</pre>

When done editing; save, compile, etc.

Check to be sure your DICOM DB Daemon and DICOM File Daemon are running (Figure 14).

Run Eclipse, load a case that has a plan, structure set, CT data, and dose.  Choose menu item Tools/Scripts, then choose the GetDicomCollection.cs script and run it.

[![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795513 "image")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795512)

_Figure 15: Running the Script_

While processing, you’ll stare at a blank DOS command prompt for a minute or so since the standard output has been redirected to a log file. When done, Notepad is shown with the results of from standard out, and the following prompt is displayed.  There is no standard error log in this case since all DICOM C-MOVE operations completed successfully.

[![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795130 "image")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795129)

_Figure 16: A successful run_

The extracted DICOM files are now sitting in the directory configured as the output directory for the VMS File Daemon, + <patient id> .  The extracted files end up in the directory **_C:\Temp\FileService\VMSFD\Brain Case_** for this example.

[![image](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795132 "image")](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=795131)

_Figure 17: The extracted DICOM files._

## Summary

Varian’s DICOM connectivity solutions provide scriptable access to all of the DICOM data in the Aria database.  This article demonstrates one approach that can be used to semi-automatically extract DICOM data from Aria with a combination of Eclipse scripting and DB Daemon scripting.  Variants of this approach will prove useful to researchers who need to gain programmatic access to the large amounts of radiotherapy DICOM data stored in their Aria databases.