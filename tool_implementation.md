## DepCharge Implementation

The Implementation challenges can be broken into a number different parts, each with its own trade offs.

#### Installation of DepCharge

It would be nice if no installation was required, but this isn't likely.  Even cmake has to be installed before it can be used.  Could be a Matlab toolbox ( don't know how toolbox update, development and maintenance works.)

Even if it isn't a formal Matlab toolbox, a permanent location for the DepCharge utilities may be needed.

#### Configuration file format

- m-file function which returns a matlab structure
  - Somewhat easier to include a function handle to enable arbitrary setup behavior
- json file which is convertible to a matlab structure
  - More generic. Clearly a data file.

#### Dependency Configuration Options

- Dependency via git
- Dependency via local URL

#### Misc

- DepCharge global installation
  - Is this desired as an option? (Probably)
  - Is the location static or configurable?
    - ~/my documents/depcharge_library
    - Could a matlab toolbox installation provide space for a library? This might be a bad idea, since the library will be associated with a version of matlab, which could change and orphan the files.
- DepCharge static configuration location
  - matlab preferences (getprefs setprefs)
  - project specific ./.depcharge/ folder is possible
- Handling path, changing and restoring path.
  - Should probably not ever store the path, so as to allow changes to be reverted by restarting matlab.  DepCharge changes the path as needed programmatically anyhow.
- Must all dependencies have a top level package?
  - Well no, for compatibility with the many tools on the Mathworks File Exchange which don't have package folders. However, this kind of namespace pollution should be discouraged.
  - **providing a top level package may be a key way for determining if a dependency is already on the path.** Without this, it may be difficult to detect that the dependency is available. This might not be too bad, if a copy of the dependency is known to the repo, and is added to the top of the path.
  - A custom function **may be required** to detect whether a dependency without a package exists on the path. If this were missing or optional, it would be hard to determine if the dependency was available or if it needed maintenance.
- Template for handling problematic dependencies
  - Elsewhere the possibility of the deplist.json specifying a custom installation script was mentioned.  Another idea would be to provide a +project/+depcharge/dependency1.m class for problem dependencies.  This class might inherit from a superclass like depcharge.DependencyTool which provides a set of method which can be defined to provide a variety of functions, such as: detecting if the library is on the path, detecting library version, installing the library, etc.
- Support for conflicting dependencies already on the user's path.
  - If a user already has package of the same name as a dependency on the path, 
- Location of _deps and/or .depcharge/ folder(s) and deplist.json file.
  - At least notionally the deplist.json could have been an m-file, and so it starts to make more sense for this file to be inside the project package folder to prevent name collisions.  Less critical if we're using a json file since it will probably be referred to by file path.
  - The assumption is that the parent folder of the +package folder is also part of the repo, and is an appropriate place to clone dependency libraries.  Is this a safe assumption? Should it be confirmed in some way?
- Matlab Projects - Probably not part of the solution.
  I need to look into Matlab Projects further and make some demos, but so far they look fairly flexible, but they don't seem to enforce good behavior either.  If Projects turn out to be part of the solution, they will be mediated by a set of best practices.
  
- depcharge execution.  How is this done? Since you don't change a directory to a package directory, how is the top level package specified? Does the user run e.g. depcharge.update() and then select the top level package in a dialog box?  Or should they provide a script to run, like +package/depcharge.m or +package/+depcharge/update.m which can be run to update the dependencies?
  - `/project_name/+project_name/+depcharge/update.m` seems like a good approach. The update.m could probably be a one liner, just calling a toolbox function which determines where it was called from.  [A proof of concepts has been created here](https://github.com/depcharge-org/example_project).


