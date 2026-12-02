# Changelog

What each published version of Embrace's Substrate contains. Versions are `major.minor.patch-embrace`
(see "Versions and releases" in README.md): major when Embrace's builds must change to use it, minor
for a new feature they can take without changes, patch for fixes only. The `-embrace` marker keeps
our versions apart from Gluon's, which are published under the same name (`com.gluonhq:substrate`).

## 2.0.0-embrace

Major version: apps must build with GraalVM 25.6 to use it. It no longer works with the Java 17
GraalVM (22.1) or Gluon's GraalVM 23.

**Based on** 1.0.0-embrace. No Gluon changes taken since.

- **Toolchain:** built for GraalVM CE 25.6.5.1 (Java 25). Java versions with more than three parts,
  such as 25.0.5.0.3, are accepted.
- **Static SDKs:** the JDK static libraries default to `25.0.5.1-embrace-1.0.0` from
  ACS-Embrace/jdk25u release `gvm-25.0.5.1-embrace-1.0.0`, and the JavaFX static SDK to
  `24-embrace-1.0.0` from ACS-Embrace/jfx release `embrace-jfx-24-v1.0.0`, for Android and iOS.
  The JDK URL can be overridden like the JavaFX one, with `-Djava.static.url` or `$JAVA_STATIC_URL`
  (https only).
- **Native image:** when the JDK library folder holds the per-library archives GraalVM 25.6 checks
  (`libjava.a.symbols` is there), it is passed as `-H:CLibraryPath`, so the app's pom needs no
  library path. Apps still add `-H:-CheckToolchain` and `-H:-ForeignAPISupport` to their
  `nativeImageArgs`.
- **Android:** type table generated on a device for GraalVM 25; isolates stay enabled with
  `-Dsubstrate.android.isolates=true` (otherwise `-H:-SpawnIsolates` as before); the placeholder
  font loader reports JNI 1.8, which GraalVM 25 requires of built-in libraries.
- **iOS:** type tables for GraalVM 25 with the file list it asks for; the fallback stubs GraalVM now
  defines itself are removed (`JVM_LoadLibrary`, `JVM_UnloadLibrary`, `JVM_IsSupportedJNIVersion`,
  `fprintfSD`, `JVM_GetManagement`); SIGPIPE is ignored at launch.
- **Tooling:** `embrace-experiment/graalvm25` holds the scripts and JDK patch used to bring up the
  GraalVM 25 path (type table generation, static JDK build).
- **Desktop targets not covered:** the static SDK releases hold only `android-aarch64` and
  `ios-arm64`, so Linux, macOS and Windows native builds have no JDK static libraries to download.
  Substrate's own HelloWorld, HelloFX, HelloFXML and HelloGluon sample tests fail for that reason
  (and the JavaFX samples do not compile against JavaFX 24 on JDK 17); the other 118 pass (5 skipped) with
  `GRAALVM_HOME` set to GraalVM 25.6.5.1.
- **Verified** on 2026-12-01 and 2026-12-02: an Android APK on a device, and the iOS app in the arm64
  simulator and on an iPhone, all reaching login.

## 1.0.0-embrace

First version under this scheme; it replaces the `0.1.x-SNAPSHOT` versions.

**Based on** Gluon Substrate 0.0.68: our history last met Gluon's at "Prepare development of 0.0.69"
(October 2025). Gluon changes taken since, one by one: #1348, #1362, #1367 and #1368.

- **Android keyboard:** the activity's input connection is the AttachExtended keyboard module's
  mirrored one, so the soft keyboard can follow the focused field (needs AttachExtended 5.0.0).
- **Android:** the native long-press context menu is turned off in favour of Embrace's own;
  16 KB memory pages for Android 15; edge-to-edge handled, and the notifications permission
  requested; target SDK 35.
- **Android stability:** `eglSwapBuffers` is wrapped so the JavaFX render thread stops driving the
  GPU after the surface is destroyed, with related Android 16 crash fixes (JNI re-entrancy during
  surface teardown, a cold-start `onActivityResult` abort, a null Intent from cancelled pickers);
  the substrate library is loaded before surface creation to avoid a rare `UnsatisfiedLinkError`.
- **Android WebView:** the bridge is routed by instance handle, with JNI lifetime and geometry
  fixes; silent page load failures are reported and the page's console is logged; an
  `embraceNative` JavaScript bridge for page-to-Java calls.
- **iOS:** the minimum iOS version is read from the project's plist, with 15.0 as default and floor
  (#1362); a scene manifest and default scene (#1367); apps installed and run with `devicectl`
  (#1368); code signing uses the provisioning profile given, when one is set (#1348); the
  QuickLook and UniformTypeIdentifiers frameworks are linked.
- **Build:** Embrace's patched JavaFX static SDK is referenced by default; Java 17 toolchain.
