# Project organization and version control

Source: `tutorials/best_practices/project_organization.rst`,
`version_control_systems.rst`.

## Folder layout

Godot is scene-centric and uses the filesystem as-is (no asset database), and
many resources live *inside* scene files rather than as loose files, so
project trees end up smaller than in engines with a separate asset DB. Group
assets close to the scenes/characters that use them rather than bucketing
purely by asset type project-wide:

```
/project.godot
/docs/.gdignore
/docs/learning.html
/models/town/house/house.dae
/models/town/house/window.png
/models/town/house/door.png
/characters/player/cubio.dae
/characters/player/cubio.png
/characters/enemies/goblin/goblin.dae
/characters/enemies/goblin/goblin.png
/characters/npcs/suzanne/suzanne.dae
/characters/npcs/suzanne/suzanne.png
/levels/riverdale/riverdale.scn
```

## Naming conventions

- **snake_case** for folder and file names, with the exception of C# scripts
  (PascalCase, matching the class name convention) — avoids case-sensitivity
  breakage when a project built on a case-insensitive filesystem (Windows,
  default macOS) is exported to/opened on a case-sensitive one (Linux).
- **PascalCase** for node names, matching built-in node naming.
- Keep third-party resources under a top-level `addons/` folder — even ones
  that aren't editor plugins — so it's obvious at a glance what's vendored
  vs. in-house. Exception: third-party assets tightly bound to one in-house
  object (e.g. a purchased rig used only by your player character) can live
  alongside that character's own folder instead.

## `.gdignore`

Drop an empty file named `.gdignore` in a folder to stop Godot importing its
contents (speeds up initial project import, hides the folder from the
FileSystem dock). Contents are ignored — it must stay empty, and unlike
`.gitignore` it does not support glob patterns. Resources under an ignored
folder can no longer be `load()`/`preload()`ed.

On Windows, create it via a trailing dot trick (`.gdignore.` — Windows drops
the trailing dot) or `type nul > .gdignore` from a command prompt.

## Case sensitivity

Windows and recent macOS default to case-*insensitive* filesystems; Linux
defaults to case-*sensitive*. Godot's exported PCK virtual filesystem is
always case-sensitive, so a project developed carelessly on
Windows/macOS can silently break on export. Stick to snake_case (lowercase)
project-wide as the default safeguard; deviate only where a language's own
style guide requires it (e.g. C# class-named files), and be consistent about
it.

Optional extra safety net on Windows 10+: make the project folder itself
case-sensitive via WSL (`fsutil file setcasesensitiveinfo <path> enable`) or
`Enable-WindowsOptionalFeature -Online -FeatureName
Microsoft-Windows-Subsystem-Linux` from an admin PowerShell (reboot
required).

## Version control

Godot aims to produce readable, mergeable files by default. Editor-level VCS
integration requires a plugin per VCS; as of the current docs, only the
official Git plugin exists (`godotengine/godot-git-plugin` on GitHub).

**Godot 4.1+ ignore list** (this differs from 3.x/4.0 — check the 3.6 docs if
targeting an older engine version, since 3.x/4.0 could leak credentials into
`export_presets.cfg`):

- `.godot/` — generated project cache data.
- `*.translation` — binary-imported translations generated from CSV.

The project manager can generate `.gitignore`/`.gitattributes` for you
automatically: choose **Git** when creating a new project, or for an existing
one use **Project → Version Control → Generate Version Control Metadata**.
The generated `.gitattributes` also enforces LF line endings, so you
generally don't need to hand-configure `core.autocrlf` — but if you do touch
Git for Windows manually, set:

```
git config --global core.autocrlf input
```

to avoid spurious LF↔CRLF modification noise.

### Git LFS for binary assets

Set up LFS **before** the first commit of large binary assets — retrofitting
onto existing history needs `git lfs migrate` (nontrivial) or, more commonly,
starting a fresh repo with LFS configured and copying files over.

```
git lfs install
git lfs track "*.glb"   # repeat per extension, or hand-edit .gitattributes
```

Starter `.gitattributes` for a Godot project using LFS:

```
# Normalize EOL for all files that Git considers text files.
* text=auto eol=lf

# Git LFS Tracking (Assets)

# 3D Models
*.fbx filter=lfs diff=lfs merge=lfs -text
*.gltf filter=lfs diff=lfs merge=lfs -text
*.glb filter=lfs diff=lfs merge=lfs -text
*.blend filter=lfs diff=lfs merge=lfs -text
*.obj filter=lfs diff=lfs merge=lfs -text

# Images
*.png filter=lfs diff=lfs merge=lfs -text
*.svg filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.jpeg filter=lfs diff=lfs merge=lfs -text
*.gif filter=lfs diff=lfs merge=lfs -text
*.tga filter=lfs diff=lfs merge=lfs -text
*.webp filter=lfs diff=lfs merge=lfs -text
*.exr filter=lfs diff=lfs merge=lfs -text
*.hdr filter=lfs diff=lfs merge=lfs -text
*.dds filter=lfs diff=lfs merge=lfs -text

# Audio
*.mp3 filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
*.ogg filter=lfs diff=lfs merge=lfs -text

# Font & Icon
*.ttf filter=lfs diff=lfs merge=lfs -text
*.otf filter=lfs diff=lfs merge=lfs -text
*.ico filter=lfs diff=lfs merge=lfs -text

# Godot LFS Specific
*.scn filter=lfs diff=lfs merge=lfs -text
*.res filter=lfs diff=lfs merge=lfs -text
*.material filter=lfs diff=lfs merge=lfs -text
*.anim filter=lfs diff=lfs merge=lfs -text
*.mesh filter=lfs diff=lfs merge=lfs -text
*.lmbake filter=lfs diff=lfs merge=lfs -text
```

Adjust the extension list to match what the project actually uses — this is
a reasonable starting point, not a mandate. LFS files are stored separately
from normal Git history; anyone cloning the repo needs Git LFS installed
locally to fetch the real file contents.
