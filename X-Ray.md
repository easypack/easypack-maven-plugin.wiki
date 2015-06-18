##How EasyPack Maven plugin works

EasyPack uses the [default build life cycle](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#Lifecycle_Reference) provided by Maven. No new phase is introduced, so any existing project that needs to use any of the provided packaging, only needs to change the value on that property. The difference with any standard packaging like jar and war, is that four Mojos are executed. 

In phase _pre-package_ three Mojos are executed: 

* _com.github.easypack:easypack-maven-plugin:libs_: creates the project's jar and copies all dependecies. 
* _com.github.easypack:easypack-maven-plugin:scripts_: creates the start scripts.
* _com.github.easypack:easypack-maven-plugin:copy_: copies any resource to the bin and/or the root folder.

In phase _package_ one of the following Mojo is executed:

* _com.github.easypack:easypack-maven-plugin:tar_: creates the final tar.
* _com.github.easypack:easypack-maven-plugin:zip_: creates the final zip.
* _com.github.easypack:easypack-maven-plugin:targz_: creates the final tar.gz.

###The project's jar

When packaging with EasyPack, a jar with the project sources is created and used in the start script. This jar, like the dependencies, is put in the bin folder. The main class and all dependencies are configured in the jar's MANIFEST.MF file. As this jar is not the project's final artifact, it won't be deployed in the Maven repository.


###The start script

The start script, for any platform, can be executed from any path, as it performs a 'cd' operation to position in the application root folder. Any relative access to the file system, from the application, will be at this path. 
