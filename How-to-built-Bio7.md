# Build Bio7

Bio7 is built with [Maven](https://maven.apache.org/) and [Eclipse Tycho](https://tycho.eclipseprojects.io/). All plugins and features are in one GitHub repository: <https://github.com/Bio7/bio7>. A build creates ready-to-run Bio7 packages for macOS (Apple Silicon), Windows (x86_64) and Linux (x86_64 and aarch64), each with its own Java runtime.

## Requirements

| | Version | Download |
|---|---|---|
| JDK (to run Maven and compile Bio7) | 25 or later | [Eclipse Temurin (Adoptium)](https://adoptium.net/) |
| Maven | 3.9 or later | <https://maven.apache.org/download.cgi> |
| Git | any | <https://git-scm.com/> |
| Eclipse (only to develop and test Bio7) | latest | [Eclipse IDE for RCP and RAP Developers](https://www.eclipse.org/downloads/packages/) |

Check the versions in a shell:

```bash
java -version
mvn -version
```

`mvn -version` must show Java 25 or later. If it shows an older version, set `JAVA_HOME` to the JDK 25 (or later) installation.

## 1. Get the source code

```bash
git clone https://github.com/Bio7/bio7.git
cd bio7
```

## 2. Download the bundled JDKs

Every Bio7 package contains its own JDK (Eclipse Temurin) and the Nashorn JavaScript engine. The script `fetch_jdks.sh` downloads them into the platform folders of the feature `com.eco.bio7.jdk` (they are not stored in Git) and checks the SHA-256 checksum of every download:

```bash
com.eco.bio7.jdk/fetch_jdks.sh                 # all platforms
com.eco.bio7.jdk/fetch_jdks.sh mac_aarch64     # only one (or several) platforms
```

The platform folders are `mac_aarch64`, `win_x86_64`, `linux_x86_64` and `linux_aarch64`. A JDK which is already in place is kept, so the script can be run again at any time (e.g., to update the JDKs). The script needs `bash`, `curl`, `shasum` and `unzip`: on Windows run it in Git Bash.

<details>
<summary>Add a JDK manually (without the script)</summary>

Download a JDK for the platform, unpack it into the platform folder of `com.eco.bio7.jdk` and rename the top folder of the unpacked JDK to `jdk`, e.g., `com.eco.bio7.jdk/win_x86_64/jdk/bin/java.exe`. On macOS the JDK keeps its bundle structure: `com.eco.bio7.jdk/mac_aarch64/jdk/Contents/Home/...`. Without the script, Nashorn is not added (JavaScript in Bio7 is then not available).
</details>

## 3. Build

In the root folder of the Git repository:

```bash
mvn -f com.eco.bio7.aggregator/pom.xml clean install
```

With several CPU cores the build is faster, e.g., with 4 threads:

```bash
mvn -T 4 -f com.eco.bio7.aggregator/pom.xml clean install
```

The first build downloads the Eclipse target platform and all dependencies (this takes a while). The target platform is defined in `com.eco.bio7.targetplatform/com.eco.bio7.targetplatform.target`; Tycho uses it automatically, nothing has to be set up in Eclipse for a build in the shell.

## 4. The result

The packages are in `com.eco.bio7.product/target/products`:

| File | Platform |
|---|---|
| `bio7-macosx.cocoa.aarch64.tar.gz` | macOS (Apple Silicon) |
| `bio7-win32.win32.x86_64.zip` | Windows (x86_64) |
| `bio7-linux.gtk.x86_64.tar.gz` | Linux (x86_64) |
| `bio7-linux.gtk.aarch64.tar.gz` | Linux (aarch64) |

The unpacked applications are in the subfolders of `target/products` (in Eclipse: refresh the folder if it is not visible). Unpack a package and start Bio7; the bundled JDK is used automatically.

### macOS

The Tycho build changes the app after the launcher was signed, so the signature of a built `Bio7.app` is invalid (and the camera can't be used). On a Mac, run after the build:

```bash
com.eco.bio7.product/macos/package_macos.sh
```

It signs the app again (ad hoc, or with a Developer ID and notarization) and creates a `.tar.gz` and a `.dmg`. See [com.eco.bio7.product/macos/README.md](https://github.com/Bio7/bio7/blob/master/com.eco.bio7.product/macos/README.md) for the details. An app which is not notarized is blocked by macOS at the first start: System Settings > Privacy & Security > **Open Anyway**.

### A build without a bundled JDK

If the platform folder of `com.eco.bio7.jdk` contains no JDK, the package has no Java runtime. Copy a JDK (25 or later) to the location given with `-vm` in `Bio7.ini` and rename its top folder to `jdk`:

* Windows and Linux: into the Bio7 installation folder (`Bio7/jdk`).
* macOS: into `Bio7.app/Contents/Eclipse` (right-click on `Bio7.app` > **Show Package Contents**), so that `Bio7.app/Contents/Eclipse/jdk/Contents/Home` exists.

For the `-vm` option, see [Eclipse.ini](https://wiki.eclipse.org/Eclipse.ini).

## Develop and test Bio7 in Eclipse

1. Install the **Eclipse IDE for RCP and RAP Developers** and add a JDK 25 (or later) in *Preferences > Java > Installed JREs*.
2. Import the projects: *File > Import > General > Existing Projects into Workspace*, select the folder of the Git repository and import all plugins and features.
3. Set the target platform: open `com.eco.bio7.targetplatform/com.eco.bio7.targetplatform.target` and click **Set as Active Target Platform** (later, after a change: **Reload Target Platform**). See also [Eclipse target platforms (vogella)](https://www.vogella.com/tutorials/EclipseTargetPlatform/article.html).
4. Start Bio7: open `com.eco.bio7.product/Bio7.product` and click **Launch an Eclipse application** (or **Debug an Eclipse application** for the debugger of Eclipse).

## Automatic builds

Every pull request is built on GitHub Actions (`.github/workflows/ci.yml`) with the same commands (`fetch_jdks.sh`, then `mvn -f com.eco.bio7.aggregator/pom.xml install`). The release packages are built by `.github/workflows/release.yml` when a version tag is pushed.

## Troubleshooting

* **"Fatal error compiling" / unsupported class file version**: Maven runs with an old Java. Check `mvn -version` and set `JAVA_HOME` to a JDK 25 or later.
* **Dependencies can't be resolved**: the first build needs internet access (the target platform and Maven Central). Run the build again, or add `-U` to update the cached dependencies.
* **Bio7 doesn't start after the build**: check that the package contains the JDK (`jdk` folder, see above) or that `-vm` in `Bio7.ini` points to a JDK 25 or later.
* **macOS: "Bio7 is damaged" or no camera**: run `package_macos.sh` (see above).

## Links

* [Eclipse Tycho documentation](https://tycho.eclipseprojects.io/doc/latest/)
* [Eclipse Tycho tutorial (vogella)](https://www.vogella.com/tutorials/EclipseTycho/article.html)
* [Eclipse Temurin (Adoptium)](https://adoptium.net/)

## Acknowledgments

Thanks to [Matthias Mailänder](https://github.com/Mailaender) who made the Maven Tycho build of Bio7 possible.
