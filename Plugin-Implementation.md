Add these lines in the `build.gradle` file located in your project's root-level:
```groovy
buildscript {
    ext.stringcare_version = '1.2'
    repositories {
        jcenter()
    }
    dependencies {
        classpath "com.stringcare:plugin:$stringcare_version"
        classpath "com.android.tools.build:gradle:3.2.1"
    }
}
apply plugin: StringCare
```
> SC doesn't work with `com.android.tools.build:3.3.0`

StringCare plugin (Gradle plugin) must work with the same version of [StringCare library](https://github.com/StringCare/AndroidLibrary) (Android dependency) that's why the version is defined in the global var `ext.stringcare_version`. If some update is released, just change this var.

> If you are using variants, I recommend you to check out [configuration page](https://github.com/StringCare/GradlePlugin/wiki/Plugin-Obfuscation) for reading multiple directories, default configuration could be insufficient.