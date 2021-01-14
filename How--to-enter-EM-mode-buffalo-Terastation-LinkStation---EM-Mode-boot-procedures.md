<h3>Introduction</h3>
<p>"What is EM and why is it not documented in the user manual?" EM is known 	both as Engineering Mode and Emergency Mode. The simplest answer that I 	can give is to help recover the NAS device to its original function. The 	reason it's not documented is because if you're unsure of what you're 	doing you can, in fact damage your NAS to the point of non-functionality. 	In lieu of this being said I will note now: <font color="#ff0000"><strong>Engineering Mode is 	for NAS firmware recovery purposes and is not to be utilized to let your 	NAS limp to its death. You may attempt booting into EM for data recovery 	purposes but it is not guaranteed to allow you to access your data if 	corrupt firmware is involved or not.</strong></font></p>
<p>&nbsp;</p>
<h3>List of Devices Covered in This FAQ</h3>
<ul>
<h4><font color="#ff0000">LinkStations</font></h4>
<li> Pro (LS-GL and LS-XHL) </li>
<li> Live (HS-DHGL and LS-CHL) </li>
<li> Pro Duo (LS-WTGL and LS-WXL) </li>
<br/>
<h4><font color="#ff0000">TeraStations</font></h4>
<li> Live (HS-DHTGL)</li>
<li> Pro (TS-TGL)</li>
<li> Pro II (TS-HGL and TS-RHGL)</li>
<li>TS III (TS-XL)</li>
</ul>
<h3>How Do I Tell if my NAS is in EM Mode?</h3>
<p>The most surefire way to tell if your NAS is in EM mode is by looking at the 	NAS Navigator. Since the NAS Navigator is a universal program which 	allows it to see multiple products (i.e. you don't need a different NAS 	Navigator program to see a LinkStation Pro Duo and a TeraStation Pro II) 	you don't need to download a separate application for each NAS. An 	alternate method (for those units equipped) is to look at the front LCD 	readout (commonly on the TeraStation series) and see if the unit has an 	IP address. More to the point within the NAS Navigator program next to 	the hostname of the NAS you should see "-EM". Sometimes when you attempt 	to put a NAS into EM the NAS Navigator will not show "-EM". This is 	acceptable if your goal is to attempt to update the firmware or access 	the files of the NAS as it is being seen on the network.</p>
<hr/>
<h2>How to put a NAS into EM</h2>
<p>Each NAS will vary whereas some will be similar in the process of being put 	into EM. So we'll start with the LinkStation series and work our way to 	the TeraStations.</p>
<p>&nbsp;</p>
<h3><font color="#ff0000">LinkStation </font><font color="#ff0000">(HS-DHGL and LS-GL)</font></h3>
<ol>
<li> Make sure that your NAS is powered off</li>
<li> Hold down the RESET/INIT button on the NAS (should be located on 	the back of the NAS)</li>
<li> While continuing to hold down the RESET/INIT button power the NAS 	on (a little tune or chime will signal a successful EM boot attempt)</li>
<li> Release the RESET/INIT button</li>
<li> It will take approximately 1 minute for the device to boot and 	acquire an IP address</li>
<p><strong>NOTE: If you still don't see the device on the NAS Navigator 	after 60 seconds then I would suggest checking out the possibility of 	performing a TFTP boot here. Please be advised that for older NAS models 	that a TFTP boot option may not be possible at which point I would suggest 	seeking the assistance of a 3<sup>rd</sup> party data recovery professional. </strong></p>
<li> Once the NAS shows up on the NAS Navigator you may attempt to 	access your data or re-flash the firmware</li>
</ol>
<p>&nbsp;</p>
<h3><font color="#ff0000">LinkStation (LS-CHL, LS-XHL, LS-WTGL and LS-WXL)</font></h3>
<p><strong>NOTE: The FUNCTION button for the LS-CHL and LS-XHL series is located on the front of the NAS whereas the LS-WTGL has the FUNC button on the back.</strong></p>
<ol>
<li> Make sure that your NAS is powered off</li>
<li> Hold down the FUNC/FUNCTION button for at least 6 seconds before powering the NAS on (LS-CHL and LS-XHL have their function button on the front whereas the LS-WTGL and LS-WXL have theirs on the back)</li>
<li> While continuing to hold down the FUNC/FUNCTION button power the NAS on           
<ul>
<p><strong>At this point it varies for these units so please read carefully:</strong></p>
<li><strong>LS-CHL and LS-XHL:</strong> The FUNCTION button will start blinking at which point you release the button and hold it down for an additional 10 seconds or until the FUNCTION button goes solid. At this point you may release the FUNCTION button</li>
<li><strong>LS-WTGL and LS-WXL:</strong> The POWER light on the front of the unit will begin blinking blue rapidly at which point you may release the FUNC button. The POWER light should turn green in approximately 60 seconds</li>
</ul>
</li>
<p><strong>NOTE: If you still don't see the device on the NAS Navigator after 120 seconds, then I would suggest performing a TFTP boot.</strong></p>
<li> Once the NAS shows up on the NAS Navigator you may attempt to access your data or re-flash the firmware</li>
</ol>
<p>&nbsp;</p>
<h3><font color="#ff0000">TeraStation (HD-HGL)</font></h3>
<ol>
<li> Make sure the NAS is powered off</li>
<li> Hold down the INIT button in the back of the NAS</li>
<li> While continuing to hold down the INIT button power the NAS on (a 	little tune or chime should signal a successful EM boot attempt)</li>
<li> Release the INIT button</li>
<li> The DIAG and POWER lights should blink in unison and the Hard Disk 	Status lights should start spinning in a ring.</li>
<li> After 120 seconds your NAS should be seen on the network by the NAS 	Navigator</li>
<p><strong>NOTE: If you're still not able to see the device after this time it could be due to the NAS performing a Disk Check. The length of the Disk Check can vary depending on the NAS size. If a Disk Check continues for more than 24 hours then I'm afraid due to the age of this unit that a TFTP option is not available and would suggest seeking the assistance of a 3<sup>rd</sup> party data recovery professional.</strong></p>
<li> Once the NAS shows up on the NAS Navigator you may attempt to access your data or re-flash the firmware</li>
</ol>
<p>&nbsp;</p>
<h3><font color="#ff0000">TeraStation (HS-DHTGL, TS-GL and TS-HGL, TS-XL)</font></h3>
<ol>
<li> Make sure the NAS is powered off</li>
<li> Open the front door that allows access to the Hard Disk Drives <strong>(you will need your key to do so if you don't have one and you're in the USA or Canada you can contact our Technical Support 24/7/365 at 866-752-6210)</strong></li>
<li> Hold down the INIT button on the middle underside of the LCD display</li>
<li> While continuing to hold down the INIT button power the NAS on (a little tune or chime will signal a successful EM boot)</li>
<li> If the LCD reads "System EM Booting" then you may release the INIT button</li>
<li> After 120 seconds the NAS Navigator should not only find the unit, but the LCD display should show a link status (i.e. IP address, Hard Disk space used, etc)</li>
<p><strong>NOTE: If you still don't see the device on the NAS Navigator or the LCD display still shows "System EM Booting" after 120 seconds, then I would suggest performing a TFTP boot.</strong></p>
<li> Once the NAS shows up on the NAS Navigator you may attempt to access your data or re-flash the firmware</li>
</ol>
<p>&nbsp;</p>
<h3><font color="#ff0000">TeraStation Rackmount (TS-RHGL)</font></h3>
<ol>
<li> Make sure the NAS is powered off</li>
<li> Carefully pull the front face plate of the NAS off (you will need your key for this if you don't have one and you're in the USA or Canada you can contact our Technical Support 24/7/365 at 866-752-6210)</li>
<li> Hold down the INIT button should be a small protrusion located on the left underside of the LCD display</li>
<li> While continuing to hold down the INIT button power the NAS on (a little tune or chime will signal a successful EM boot)</li>
<li> Release the INIT button</li>
<li> After 120 seconds the NAS Navigator should not only find the unit, but the LCD display should show a link status (i.e. IP address, Hard Disk space used, etc)</li>
<p><strong>NOTE: If you still don't see the device on the NAS Navigator or the LCD display still shows "System EM Booting" after 120 seconds, then I would suggest performing a TFTP boot.</strong></p>
<li> Once the NAS shows up on the NAS Navigator you may attempt to access your data or re-flash the firmware</li>
</ol> 