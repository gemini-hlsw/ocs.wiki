## Data Manager Testing Results

Notes and results from the Data Manager test session on July 6, 2015 at Gemini South.

### Raw File Copying

* Raw files are copied from the DHS directory to the "dataflow" directory in a temp file whose name is the same as the FITS file but with extension ".tmp".  Only when an MD5 checksum computed on the source FITS file and the temp file match is the `x.fits.tmp` file [renamed](https://github.com/gemini-hlsw/ocs/blob/develop/bundle/edu.gemini.dataman.app/src/main/java/edu/gemini/dataman/raw/RawCopier.java#L224-L226)  to `x.fits`.

* "dhs" directory polling is done in a separate timer task which runs in a separate thread and only worries about copying raw datasets to the working "dataflow" directory.  I had thought perhaps the limit of 10 worker threads which was introduced due to a limit on the number of remote connections accepted by the GSA base facility machines might be introducing a delay but that doesn't seem to be the case.

### Timing Results
* It takes up to 25 seconds to do a full scan of the “dataflow” working directory looking for random new datasets but only a bit over 1 second to do a full scan of the dhs directory.  Of course it is the “active set” scan of expected next datasets we’re more concerned with.

<table>
<tr>
<th>Label</th> <th>File</th> <th>End Dataset</th> <th>Found</th> <th>Copy Complete</th> <th>Elapsed Time</th> <th>Notes</th>
</tr>
<tr>
<td>GS-CAL20150706-1-001</td> <td>S20150706S0002</td><td>11:45:26</td><td>11:47:25</td><td>11:47:31</td><td>2:05</td><td>Picked up by full scan.</td>
</tr>
<tr>
<td>GS-CAL20150706-1-002</td><td>S20150706S0003</td><td>11:47:00</td><td>11:47:25</td><td>11:47:35</td><td>0:35</td><td>Picked up by full scan.</td>
</tr>
<tr>
<td>GS-CAL20150706-1-003</td><td>S20150706S0004</td><td>11:48:35</td>
</tr>
<tr>
<td>GS-CAL20150706-1-004</td><td>S20150706S0005</td><td>11:58:11</td>
</tr>
<tr>
<td>GS-CAL20150706-1-004 (dup)</td><td>S20150706S0006</td><td>?</td>
</tr>
<tr>
<td>GS-CAL20150706-1-005</td><td>S20150706S0007</td><td>12:00:00</td> 
</tr>
<tr>
<td>GS-CAL20150706-1-006</td><td>S20150706S0008</td><td>12:00:37</td> 
</tr>
<tr>
<td>GS-CAL20150706-1-007</td><td>S20150706S0009</td><td>12:01:15</td>
</tr>
<tr>
<td>GS-CAL20150706-1-008</td><td>S20150706S0010</td><td>12:01:51</td>
</tr>
<tr>
<td>GS-CAL20150706-1-009</td><td>S20150706S0011</td><td>12:02:29</td>
</tr>
<tr>
<td>GS-CAL20150706-1-010</td><td>S20150706S0012</td><td>12:03:06</td>
</tr>
<tr>
<td>GS-CAL20150706-1-011</td><td>S20150706S0013</td><td>12:03:34</td>
</tr>
<tr>
<td>GS-CAL20150706-1-012</td><td>S20150706S0014</td><td>12:04:03</td>
</tr>
<tr>
<td>GS-CAL20150706-1-013</td><td>S20150706S0015</td><td>12:04:31</td>
</tr>
<tr>
<td>GS-CAL20150706-1-014</td><td>S20150706S0016</td><td>12:05:00</td>
</tr>
<tr>
<td>GS-CAL20150706-1-015</td><td>S20150706S0017</td><td>12:05:28</td>
</tr>
<tr>
<td>GS-CAL20150706-1-016</td><td>S20150706S0018</td><td>12:05:53</td>
</tr>
<tr>
<td>GS-CAL20150706-1-017</td><td>S20150706S0019</td><td>12:06:18</td>
</tr>
<tr>
<td>GS-CAL20150706-1-018</td><td>S20150706S0020</td><td>12:06:42</td>
</tr>
<tr>
<td>GS-CAL20150706-1-019</td><td>S20150706S0021</td><td>12:07:07</td>
</tr>
<tr>
<td>GS-CAL20150706-1-020</td><td>S20150706S0022</td><td>12:07:32</td>
</tr>
<tr>
<td>GS-CAL20150706-1-021</td><td>S20150706S0023</td><td>12:08:04</td>
</tr>
<tr>
<td>GS-CAL20150706-1-022</td><td>S20150706S0024</td><td>12:08:25</td>
</tr>
<tr>
<td>GS-CAL20150706-1-023</td><td>S20150706S0025</td><td>12:08:45</td>
</tr>
<tr>
<td>GS-CAL20150706-1-024</td><td>S20150706S0026</td><td>12:09:05</td>
</tr>
<tr>
<td>GS-CAL20150706-1-025</td><td>S20150706S0027</td><td>12:11:09</td>
</tr>
<tr>
<td>GS-CAL20150706-1-026</td><td>S20150706S0028</td><td>12:11:42</td>
</tr>
<tr>
<td>GS-CAL20150706-1-027</td><td>S20150706S0029</td><td>12:12:16</td>
</tr>
<tr>
<td>GS-CAL20150706-1-028</td><td>S20150706S0030</td><td>12:12:49</td>
</tr>
<tr>
<td>GS-CAL20150706-1-029</td><td>S20150706S0031</td><td>12:13:22</td>
</tr>
<tr>
<td>GS-CAL20150706-1-030</td><td>S20150706S0032</td><td>12:13:55</td>
</tr>
</table>