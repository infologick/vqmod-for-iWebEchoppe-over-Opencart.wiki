<p>#Example of use</p>
<p><em>Script</em></p>
<pre>
&lt;file name="system/library/log.php">
	&lt;operation error="log" info="Easy grabable character at the beginning of each msg in order to help regex construction inside the log contenu">
		&lt;search regex="trueButAppliedOnFullFile">&lt;![CDATA[
			~public\s+function\s+write\s*\(\$message\)\s*\{(?:[^{}]|(?R))*\}~s
]]>&lt;/search>
		&lt;add position="replace">&lt;[CDATA[
			public function write($message) {
				fwrite($this->handle, '•' . date('Y-m-d G:i:s') . ' - ' . print_r($message, true) . "\n");
			}</span>
]]>&lt;/add>
	&lt;/operation>
&lt;/file>
</pre>

The following three lines…:
<span style="background-color: dark-grey; color: yellow;">public function write($message) {<br>
	fwrite($this->handle, '•' . date('Y-m-d G:i:s') . ' - ' . print_r($message, true) . "\n");<br>
}</span>…watch together with the regex and are replaced together.