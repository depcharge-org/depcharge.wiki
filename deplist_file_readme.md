# Creating a deplist.json Configuration File

The `deplist.json` file is used to specify dependencies for your Matlab project when using the DepCharge dependency manager. This README explains how to create and structure this file.

## Basic Structure

The `deplist.json` file is a JSON object with the following top-level fields:

- `project_name`: (Required) The name of your project.
- `version`: (Required) The version of your project.
- `dependencies`: (Required) An array of dependency objects.
- `global_installation_directory`: (Optional) Path for global installations.
- `allow_later_versions`: (Optional) Boolean to allow later versions of dependencies.
- `recursive_dependencies`: (Optional) Boolean to resolve dependencies recursively.

## Specifying Dependencies

Each dependency in the `dependencies` array is an object with the following fields:

- `name`: (Required) The name of the dependency.
- `type`: (Required) The type of the dependency source. Can be "git", "path", or "zip".
- `url`: (Required for "git" and "zip" types) The URL of the git repository or zip file.
- `path`: (Required for "path" type) The local path to the dependency.
- `version`: (Optional) The version, tag, or branch to use (for git dependencies).
- `required_version`: (Optional) Boolean indicating if the exact version is required.
- `installation`: (Optional) Can be "local" or "global". Defaults to "local".
- `installation_script`: (Optional) Path to a custom installation script.

## Example

Here's an example `deplist.json` file:

```json
{
  "project_name": "ExampleProject",
  "version": "1.0.0",
  "dependencies": [
    {
      "name": "UtilityLibrary",
      "type": "git",
      "url": "https://github.com/example/utility-library.git",
      "version": "tag:v2.0",
      "required_version": true,
      "installation": "local"
    },
    {
      "name": "LocalTool",
      "type": "path",
      "path": "../LocalTool",
      "installation": "local"
    },
    {
      "name": "FileExchangeTool",
      "type": "zip",
      "url": "https://www.mathworks.com/matlabcentral/fileexchange/download.zip",
      "installation": "global"
    }
  ],
  "global_installation_directory": "C:/MatlabTools",
  "allow_later_versions": false,
  "recursive_dependencies": true
}
```