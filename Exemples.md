<p>#Examples of use</p>

[snip]
Cf. <a href="https://github.com/vqmod/vqmod/wiki/Examples" target="_blank">https://github.com/vqmod/vqmod/wiki/Examples</a>
[/snip]

<br><br><br>
<p><em>Script with "trueButAppliedOnFullFile"</em></p>
<pre>
&lt;file name="system/library/log.php">
	&lt;operation error="log" info="Easy grabable character • at the beginning of each msg in order to help regex construction inside the log contenu">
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

<br><br><br>
<p><em>Explanation</em></p>
Above, the following three lines…:<br>
<pre>
public function write($message) {
	fwrite($this->handle, '•' . date('Y-m-d G:i:s') . ' - ' . print_r($message, true) . "\n");
}
</pre>
…match together with the regex and are replaced together.