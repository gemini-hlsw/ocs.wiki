## Data Manager Testing Results

Notes and results from the Data Manager test session on July 6, 2015 at Gemini South.

### Raw File Copying

* Raw files are copied from the DHS directory to the "dataflow" directory in a temp file whose name is the same as the FITS file but with extension ".tmp".  Only when an MD5 checksum computed on the source FITS file and the temp file match is the `x.fits.tmp` file [renamed](https://github.com/gemini-hlsw/ocs/blob/develop/bundle/edu.gemini.dataman.app/src/main/java/edu/gemini/dataman/raw/RawCopier.java#L224-L226)  to `x.fits`.

* "dhs" directory polling is done in a separate timer task which runs in a separate thread and only worries about copying raw datasets to the working "dataflow" directory.  I had thought perhaps the limit of 10 worker threads which was introduced due to a limit on the number of remote connections accepted by the GSA base facility machines might be introducing a delay but that doesn't seem to be the case.

* Full scan period every 2 minutes.  Active scan of expected next datasets poll period is 5 seconds.  First datasets of the night are picked up by full scan and subsequent ones should be found by the active scan.


### Timing Results
* It takes up to 25 seconds to do a full scan of the “dataflow” working directory looking for random new datasets but only a bit over 1 second to do a full scan of the dhs directory.  Of course it is the “active set” scan of expected next datasets we’re more concerned with.

* The copy time is quick once the dataset appears in the DHS directory.  When there is a delay much longer than the 5 second active set poll period, it is a delay waiting for the DHS to write the dataset to disk.

* _Label_ - Dataset Label as seen in the OT (prefixed with GS-CAL20150706-1-).

* _File_ - FITS file name (prefixed with S20150706S and with `.fits` suffix).

* _End Dataset_ - The time at which that the seqexec sends the end dataset event.

* _Found_ - When the poller first sees the file on disk in the dhs directory.

* _Copy Comp._ - The timestamp logged when the file has been successfully copied from "dhs" to "dataflow".

* _Copy (s)_ - How long the copy takes, in seconds.

* _Elapse (m:ss)_ - Time between Dataset End event from seqexec and dataset appearance in "dataflow".  This includes whatever overhead is involved in having the DHS write the dataset to disk as well as the delay between poll periods and the copy time itself.

<table>
<caption>Datasets for GS-CAL20150706-1 / S20150706S</caption>
<tr>
<th>Label</th> <th>File</th> <th>End Dataset</th> <th>Found</th> <th>Copy Comp.</th> <th>Copy (s)</th> <th>Elapse (m:ss)</th> <th>Notes</th>
</tr>
<tr>
<td>001</td><td>0002</td><td>11:45:26</td><td>11:47:25</td><td>11:47:31</td><td>5.7</td><td>2:05</td><td>Picked up by full scan.</td>
</tr>
<tr>
<td>002</td><td>0003</td><td>11:47:00</td><td>11:47:25</td><td>11:47:35</td><td>3.7</td><td>0:35</td><td>Picked up by full scan.</td>
</tr>
<tr>
<td>003</td><td>0004</td><td>11:48:35</td><td>11:48:38</td><td>11:48:42</td><td>3.6</td><td>0:07</td><td></td>
</tr>
<tr>
<td>004</td><td>0005</td><td>11:50:07</td><td>11:50:13</td><td>11:50:16</td><td>3.2</td><td>0:09</td><td>No end dataset / aborted</td>
</tr>
<tr>
<td>004*</td><td>0006</td><td>11:58:11</td><td>11:58:43</td><td>11:58:47</td><td>3.5</td><td>0:36</td><td>Duplicate</td>
</tr>
<tr>
<td>005</td><td>0007</td><td>12:00:00</td><td>12:00:13</td><td>12:00:17</td><td>3.4</td><td>0:17</td><td></td>
</tr>
<tr>
<td>006</td><td>0008</td><td>12:00:37</td><td>12:00:48</td><td>12:00:49</td><td>0.9</td><td>0:12</td><td></td>
</tr>
<tr>
<td>007</td><td>0009</td><td>12:01:15</td><td>12:01:18</td><td>12:01:20</td><td>1.5</td><td>0:05</td><td></td>
</tr>
<tr>
<td>008</td><td>0010</td><td>12:01:51</td><td>12:02:48</td><td>12:02:49</td><td>0.9</td><td>0:58</td><td></td>
</tr>
<tr>
<td>009</td><td>0011</td><td>12:02:29</td><td>12:02:48</td><td>12:02:50</td><td>1.1</td><td>0:21</td><td></td>
</tr>
<tr>
<td>010</td><td>0012</td><td>12:03:06</td><td>12:03:18</td><td>12:03:19</td><td>1.0</td><td>0:13</td><td></td>
</tr>
<tr>
<td>011</td><td>0013</td><td>12:03:34</td><td>12:03:49</td><td>12:03:49</td><td>0.6</td><td>0:15</td><td></td>
</tr>
<tr>
<td>012</td><td>0014</td><td>12:04:03</td><td>12:04:19</td><td>12:04:19</td><td>0.5</td><td>0:16</td><td></td>
</tr>
<tr>
<td>013</td><td>0015</td><td>12:04:31</td><td>12:04:49</td><td>12:04:49</td><td>0.5</td><td>0:18</td><td></td>
</tr>
<tr>
<td>014</td><td>0016</td><td>12:05:00</td><td>12:05:19</td><td>12:05:19</td><td>0.5</td><td>0:19</td><td></td>
</tr>
<tr>
<td>015</td><td>0017</td><td>12:05:28</td><td>12:05:51</td><td>12:05:51</td><td>0.6</td><td>0:23</td><td></td>
</tr>
<tr>
<td>016</td><td>0018</td><td>12:05:53</td><td>12:06:00</td><td>12:06:01</td><td>0.8</td><td>0:08</td><td></td>
</tr>
<tr>
<td>017</td><td>0019</td><td>12:06:18</td><td>12:06:30</td><td>12:06:31</td><td>0.5</td><td>0:13</td><td></td>
</tr>
<tr>
<td>018</td><td>0020</td><td>12:06:42</td><td>12:07:00</td><td>12:07:01</td><td>0.5</td><td>0:19</td><td></td>
</tr>
<tr>
<td>019</td><td>0021</td><td>12:07:07</td><td>12:07:25</td><td>12:07:26</td><td>0.7</td><td>0:19</td><td></td>
</tr>
<tr>
<td>020</td><td>0022</td><td>12:07:32</td><td>12:08:00</td><td>12:08:01</td><td>1.0</td><td>0:29</td><td></td>
</tr>
<tr>
<td>021</td><td>0023</td><td>12:08:04</td><td>12:08:10</td><td>12:08:11</td><td>0.3</td><td>0:07</td><td></td>
</tr>
<tr>
<td>022</td><td>0024</td><td>12:08:25</td><td>12:08:45</td><td>12:08:46</td><td>0.3</td><td>0:21</td><td></td>
</tr>
<tr>
<td>023</td><td>0025</td><td>12:08:45</td><td>12:08:50</td><td>12:08:51</td><td>0.3</td><td>0:06</td><td>1s + poll period</td>
</tr>
<tr>
<td>024</td><td>0026</td><td>12:09:05</td><td>12:09:15</td><td>12:09:16</td><td>0.2</td><td>0:11</td><td></td>
</tr>
<tr>
<td>025</td><td>0027</td><td>12:11:09</td><td>12:11:46</td><td>12:11:46</td><td>0.3</td><td>0:37</td><td></td>
</tr>
<tr>
<td>026</td><td>0028</td><td>12:11:42</td><td>12:11:46</td><td>12:11:47</td><td>0.9</td><td>0:05</td><td></td>
</tr>
<tr>
<td>027</td><td>0029</td><td>12:12:16</td><td>12:12:21</td><td>12:12:22</td><td>1.1</td><td>0:06</td><td>1s + poll period</td>
</tr>
<tr>
<td>028</td><td>0030</td><td>12:12:49</td><td>12:12:51</td><td>12:12:51</td><td>0.8</td><td>0:03</td><td></td>
</tr>
<tr>
<td>029</td><td>0031</td><td>12:13:22</td><td>12:13:26</td><td>12:13:27</td><td>1.0</td><td>0:05</td><td></td>
</tr>
<tr>
<td>030</td><td>0032</td><td>12:13:55</td><td>12:14:01</td><td>12:14:02</td><td>1.5</td><td>0:07</td><td></td>
</tr>
</table>