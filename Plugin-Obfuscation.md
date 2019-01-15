StringCare will obfuscate all string tags with `hidden="true"` as attribute.
```xml
<resources>
    <string name="app_name">String Obfuscator Sample</string>
    <string name="hello" hidden="true">
        <br><b>Hello <i>Mr O'Callaghan</i></b>
        <br>No, I'm talking with my father.
        <br>Yes yes, but <strong>take it easy</strong>.<br>
    </string>
    <string name="test_a" hidden="true">%1$s (%2$d)</string>
</resources>
```
Get obfuscated strings resources by calling:
```java
String deobfuscated = SC.deobfuscate(R.string.hello);
```
> Check out [StringCare Android Library](https://github.com/StringCare/AndroidLibrary) repository for more information.

#### Gradle Console Output Example
```
...
:app:generateDebugResValues UP-TO-DATE
:app:generateDebugResources UP-TO-DATE
:app:mergeDebugResources
:app:debug:B8:DC:47:58:9B:5F:2C:21:45:C4:04:37:0E:56:53:DC:24:6B:2C:66
:app:backupStringResources
	- values/strings.xml
:app:encryptStringResources
	- values/strings.xml
		[<br><b>..] - [A8590C43DA85D67..]
:app:mergeDebugResources UP-TO-DATE
:app:restoreStringResources
	- values/strings.xml
:app:createDebugCompatibleScreenManifests UP-TO-DATE
...
```
    
The plugin won't work if there is no config defined for the selected variant:
```bash
...
:app:mergeReleaseResources
    🤯 no config defined for variant release
:app:createReleaseCompatibleScreenManifests
...
```