## File Structure
- Based on [Unitys Guidlines](https://unity.com/how-to/organizing-your-project)
- Folders should not include spaces
- organize files by username
- Folder names should follow PascelCase and attempt to be a single word
- Empty folders require a .keep file to avoid errors with git
- Avoid underscores, spaces, and hyphens, naming assets should follow PascelCase
- Create new scenes when working on a new focus

```
GP2_fpsProject
└── [...] 
   └── Assets
      ├── USERNAME
      │  ├── Art
      │  │  ├── Materials
      │  │  ├── Models
      │  │  └── Textures
      │  ├── Audio
      │  │  ├── Music
      │  │  └── Sound
      │  ├── Code
      │  │  ├── Scripts
      │  │  └── Shaders
      │  ├── Docs
      │  └── Level
      │  │  ├── Prefabs
      │  │  ├── Scenes
      │  │  └── UI
      │  └── External
      └── Thirdparty
```