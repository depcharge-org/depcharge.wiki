# DepCharge Documentation

The DepCharge project is a set of MATLAB best practices, along with the DepCharge utility, which enables these best practices.  Much of the effort revolves around compensating for deficiencies in Matlab's handling of packages and namespaces, particularly nested namespaces.

___

DepCharge Matlab dependency manager key features:

- In project deplist file specifies all Project dependencies. 
- Dependencies managed automatically
  - Pulled to project dependencies folder from specified git path with given commit/branch/tag
  - packages added to the path
  - (optionally) verify correct version
- Recursive project dependency management. Solves a key deficiency of **Git Submodules**, namely handling multiple dependencies with the same dependencies.

---

#### Page Index

- [user_stories](user_stories)

- [general discussion(needs editing)](b_discussion)

- [deplist.json readme](deplist_file_readme)

- [deplist.json](deplist.json)

- [depcharge_schema.json](depcharge_schema.json)

- Continuum of MATLAB Practices for Project Organization

- MATLAB [Best Practices](suggested_best_practices) according to DepCharge

  - Project folder layout
  - Project dependency handling

- DepCharge Tool Design

  

---

## Original Discussion

[toc]

---

DepCharge Matlab dependency manager. The killer feature we're trying to emulate is cmake fetch content, which takes a list of libraries, their git url, and commit/tag/branch designation, clones the repo to a dependencies folder, and  adds it to a C++ build.  In the best case, it frees the user up from having to think about dependencies at all, since any that are required are installed automatically.

At this point, DepCharge is a concept looking for the correct implementation. There are numerous design decisions which need to be analyzed to ensure that the core objectives can be satisfied appropriately.   
[DepCharge User Stories](user_stories)

## The Problem

Library design in MATLAB is a struggle.  As developers we are encouraged to write reusable code, but in MATLAB, once we've written good, reusable code, we are then faced with a variety of dilemmas which punish our good behavior.

Perhaps we're working on the Alpha project when we created a utility which automatically tiles figures on a designated screen or portion of a screen. This utility saves us time during analysis, and it saves time during coding. It provides a better workflow, and is generally useful.  

In fact, our Utility would be very useful on a unrelated project Beta, with a different team.  We copy the Utility into the Beta project. For better organization and to avoid name collisions, both projects exist within package folders, +alpha and +beta respectively. Unfortunately, this means that all the internal function calls in our utility will have to have their names changed.  +alpha.fig_utility.* will have to change to +beta.fig_utility.*
Our Beta teammates appreciate the new utility and begin adding features and fixing bugs. Now our codebases are diverging.

To avoid code duplication and missed bug fixes, we decide to move the fig_utility package to a new repository for unified maintenance.  Once again, every function call must have its signature modified, since Matlab has no way to indicate that a block of code is within a namespace.
There is disagreement here, however, because although this split may theoretically improve some maintenance issues, it creates new ones.  Namely, it makes installing the project Alpha or Beta more complicated, as now fig_utility and alpha have to be downloaded and added to the path separately. What may have been easy to download and run before now becomes somewhat of a project, and may no longer be worth the trouble to some users.

To ease installation somewhat, git submodules are utilized.  This

- What package name should I use? Hard to change.
  - Deeply nested packages get used to simplify delivery and installation and avoid modifying the path. However, these lengthen calls everywhere, and make separating sub-packages challenging, sometimes requiring significant manual work.
- Should I separate general utilities into stand alone packages
- Library/Package/Repository Organization
- Automatic Dependency installation

## Alternative Solutions

#### Git Submodules 

Tom M used these with success for a while.  

Works ok for A -> U, but less so for A -> U & B , B -> U

```mermaid
---
title: Entangled Dependencies
---
flowchart LR
	A --> U & B
    B --> U

```
#### Matlab Projects

Could be part of the solution implementation, or not.
I need to look into Matlab Projects further and make some demos, but so far they look fairly flexible, but they don't seem to enforce good behavior either.  If Projects turn out to be part of the solution, they will be mediated by a set of best practices.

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
  - At least notionally the deplist.json could have been an m-file, and so it starts to make more sense for this file to be inside the project package folder to prevent name collissions.  Less critical if we're using a json file since it will probably be referred to by file path.
  - The assumption is that the parent folder of the +package folder is also part of the repo, and is an appropriate place to clone dependency libraries.  Is this a safe assumption? Should it be confirmed in some way?
- depcharge execution.  How is this done? Since you don't change a directory to a package directory, how is the top level package specified? Does the user run e.g. depcharge.update() and then select the top level package in a dialog box?  Or should they provide a script to run, like +package/depcharge.m or +package/+depcharge/update.m which can be run to update the dependencies?