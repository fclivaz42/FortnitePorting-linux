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
