# Build and Release on UAT and PRD

1. Push something to `main`.
2. Build the project by manually triggering the `Build and Release` job in the GitHub actions.
3. __Auto deploy to__: `none` for only build and not deploy, `UAT` for testing at https://uat-railmapgen.github.io/, and `PRD` for production release.
4. __Bump version__: Increase version for which level during build.
![image](https://github.com/user-attachments/assets/6edf380c-3c13-46fe-ae17-6089ccf5e458)
