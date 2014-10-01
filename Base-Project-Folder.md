Roam has the ability to load projects from a list of base project folders. These folders should contain normal Roam project folders. 

To add a path to search for projects edit the `projectpaths: []` variable defined in `project.config`

Example:

```
projectpaths:
- C:\RoamProjects
- C:\OtherRoamProjects
```

All paths, including the base `{install}\projects` folder will be searched when loading Roam.

Config Manager will also load projects found in each one of the listed folders.