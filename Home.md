# BONK
- [See Bonk Documentation Home](./documentation/home.md)  
- [Bonk User Stories](./documentation/bonk_user_stories.md)

---

The Bonk project is a set of MATLAB best practices, along with the Bonk utility, which enables these best practices.  Much of the effort revolves around compensating for deficiencies in Matlab's handling of packages and namespaces, particularly nested namespaces.

___

BONK Matlab dependency manager key features:

- In project bonk_setup file specifies all Project dependencies. 
- Dependencies managed automatically
  - Pulled to project dependencies folder from specified git path with given commit/branch/tag
  - packages added to the path
  - (optionally) verify correct version
- Recursive project dependency management. Solves a key deficiency of **Git Submodules**, namely handling multiple dependencies with the same dependencies.
