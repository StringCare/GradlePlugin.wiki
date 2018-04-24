By default StringCare plugin looks for `strings.xml` files in `src/main/res` folder per module of your Android project but, let's suppose we this application project (`app` and `library`).
<p align="center"><img width="100%" vspace="20" src="https://github.com/StringCare/AndroidPlugin/raw/master/images/schema.png"></p>

With this schema and no configuration defined, only two files will be encrypted at compilation time.
<p align="center"><img width="60%" vspace="20" src="https://github.com/StringCare/AndroidPlugin/raw/master/images/no_config.png"></p>

StringCare allows to add more folder resources and string files for find strings to hide.
```groovy
apply plugin: StringCare
stringcare {
    modules {
        app {
            stringFiles = ['strings.xml',"more_strings.xml"]
            srcFolders = ['src/main', "src/other_variant_source"]
        }
        library {
            srcFolders = ['src/other_folder/main']
        }
    }
}
```