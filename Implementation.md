In project's `build.gradle` file:
```groovy
buildscript {
    ext.stringcare_version = '0.7'
    repositories {
        jcenter()
    }
    dependencies {
        classpath "com.stringcare:plugin:$stringcare_version"
    }
}
apply plugin: StringCare
```
StringCare plugin (Android Studio plugin) must work with the same version of [StringCare library](https://github.com/StringCare/AndroidLibrary) (Android dependency) that's why version is defined in the global var `ext.stringcare_version`. If some update is released, just change this var.