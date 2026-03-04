# vQmod Change Log

## HISTORY

### v2.6.6.000001 - 2026-Mar-04 - infologick.eirl_at_laposte.net
* Added value “trueButAppliedOnFullFile“ in attribute named 'regex'. In an *.xml file describing the operations, within an &lt;operation>, the attribute named 'regex' of the &lt;search> has three values: “false“, “true” and a new one: “trueButAppliedOnFullFile“. regex=“trueButAppliedOnFullFile“ allows to <b>search and replace through regex</b>, by doing it across the <u>entire content of the file</u> to which change operations are checked and applied (as a reminder, the said regex=“true” value only searches and replaces in each line (line by line) of the said file). In short, it is now easier to search and replace entire methods with regex=“trueButAppliedOnFullFile“.

### v2.6.2 - 2017-Jun-22 - Qphoria_at_gmail.com
[snip of <a href="https://github.com/vqmod/vqmod/wiki/Changelog" target="_blank">old changes logged in the original forked repository ↓</a>]