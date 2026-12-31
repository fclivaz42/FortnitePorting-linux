# Local Linux Maintenance

## Blender extension installation

Verified on Manjaro Linux with Blender 5.3.

The Fortnite Porting plugin manager cannot determine the
version of the Linux Blender executable at /usr/bin/blender.

After compiling Fortnite Porting, package the extension
manually from the repository root:

    blender --command extension build \
        --source-dir "$PWD/plugins/Blender/fortnite_porting" \
        --output-dir "$HOME/Downloads"

Install the resulting ZIP through Blender's Install from
Disk functionality and enable Fortnite Porting.

The embedded UEFormat importer is populated during the
Fortnite Porting build.

## Extension version detection correction

Affected file:
plugins/Blender/fortnite_porting/utils.py

Symptom:
KeyError: 'fortnite_porting'

Cause:
Manual installation does not generate
fortnite_porting_meta.json. The fallback assumes a legacy
Python module namespace and fails under Blender's extension
namespace.

Correction:
- Import tomllib.
- Add _manifest_version(), reading the version field from
  blender_manifest.toml.
- Replace both hardcoded sys.modules version fallbacks in
  _read_meta_version() with _manifest_version().

No modification of blender_manifest.toml is required.

The complete correction is retained in the local Git
maintenance branch and can be reapplied after upstream
updates.

Verification:
- Extension installed and enabled successfully.
- Blender import server listening on 127.0.0.1:40000.
- Animation transfer and playback confirmed.
- Minor character-specific pose differences remain.

Verified: 2026-12-31.

## CUE4Parse compatibility

Original revision:
bd2dc090b490f8ac60441796a756c35ec3f65882

Corrected revision:
6c7da19477a230874e8bd76bdb09865b5e3e9117

The corrected revision is also used by the official
Fortnite Porting v4.4.1 release.

The original revision produced archive-reading errors,
arithmetic overflows and out-of-memory termination while
registering Fortnite 44.10 archives.

The updated dependency corrected the parser failure.
Successful animation import and playback were subsequently
verified.

The dependency revision is recorded in the local Git branch.

## Native Linux build

Requirements verified:
- Manjaro Linux, x86-64
- .NET SDK 10.0.116

From the repository root:

    git submodule update --init --recursive

    dotnet build src/FortnitePorting/FortnitePorting.csproj \
        --configuration Release \
        --runtime linux-x64 \
        --no-self-contained \
        -p:PublishSingleFile=false \
        -p:EmbedUpdater=false \
        '-clp:ErrorsOnly;Summary'

Launch:

    dotnet src/FortnitePorting/bin/Release/net10.0/linux-x64/FortnitePorting.dll

The native build succeeds with zero compilation errors.
Windows-specific API warnings remain.

