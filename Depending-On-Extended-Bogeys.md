## Template Project

To easily integrate Extended Bogeys into a new project you can use our template <a href="https://github.com/Rabbitminers/Extended-Bogeys-Template">Here</a><sup>TODO</sup> with Create, Flywheel, Registrate, Sponge and JEI setup. If you have an existing project and wish to integrate Extended Bogeys you can do so like this:

## For Existing Projects

#### Implementation

Extended bogeys ~~is~~ will will be hosted on Curse Maven to integrate it into your project. First you will need to declare the Curse Maven repository in `build.gradle` like so:
``` gradle
// /build.gradle
repositories {
    maven {
        name = 'curse maven'
        url = 'https://cursemaven.com'
    }
}
```
Add the following within the `dependencies` block of `build.gradle` to define Extended Bogeys as a dependency.
``` gradle
// /build.gradle
dependencies {
    implementation fg.deobf(curse.maven:extendedbogeys-${extended_bogeys_project_id}:${extended_bogeys_file_id})
}
```
And add the following properties to `gradle.properties`, if you want to depend on a specific version of extended bogeys instructions for finding file and project id's can be found <a href="https://www.cursemaven.com/">Here</a>
``` gradle
// /gradle.properties
extended_bogeys_project_id = TODO
extended_bogeys_file_id = TODO
```

Please note you will also need to integrate Create and its dependencies with your project, if you have not done so already follow the <a href="https://github.com/Creators-of-Create/Create/wiki/Depending-on-Create"> Depending On Create </a> page from the Wiki

#### Production Environment Dependency

To provide a warning/error when Extended Bogeys is not installed or has the wrong version in production add a dependency to `mods.toml` so that the Mod Loader is aware that your mod depends on Extented Bogeys and to raise an error if it is not present, this can be done like so:

``` toml
# resources/META-INF/mods.toml
[[dependencies.yourmodid]]
    modId="extendedbogeys"
    mandatory=true
    versionRange="[1.0.0,)"
    ordering="NONE"
    side="BOTH"
```


