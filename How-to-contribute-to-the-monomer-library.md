If you find problems (and want to make changes), there are three options:

- Option 1: as a member of the repository
  - Tell us your github account
  - Clone the repository, create a branch (from the latest master!), commit, push, and then make a PR
  - Members may add further commits
- Option 2: as an external contributor
  - Fork the repository, and the rest is the same (but push to your forked repository, and make a PR from it)
  - Please [allow edits from maintainers](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/allowing-changes-to-a-pull-request-branch-created-from-a-fork); otherwise members cannot add necessary fix
- Option 3: [create an issue](https://github.com/MonomerLibrary/monomers/issues)

The master branch is protected, so any change is only possible via pull request (it means you will not break the master).

## How to add a new monomer
1. Create a cif file (using Acedrg or whatever)
2. Run [post_acedrg](https://github.com/MonomerLibrary/Ligand-Tools/tree/main/fix-groups) script to fix the group name and add an alias if needed
3. Put the file into a right location (Don’t use [Windows-reserved file names](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file#naming-conventions)!)
4. Add to comp_list in list/mon_lib_list.cif

Example: [#12](../pull/12)

## How to add a new link/modification
1. Create a link description using Acedrg, with the latest monomer library (important!)
   - If you want to make a group-general link, you need to first make a link using a representative monomer and then modify it manually
   - You may need to change mod id if it is duplicated
   - Keep link id and mod id within 8 letters (for now)
   - It is better to use the existing modification if it essentially does the same thing
2. Add descriptions to list/mon\_lib\_list.cif (link\_list, mod\_list, and add your link\_* and mod\_* blocks)
3. Run `sed -n '/^data_link_list/,$p' list/mon_lib_list.cif > links_and_mods.cif` to update links_and_mods.cif.
4. Please write the Acedrg link instruction and example PDB codes in a description of the PR

Example: [#3](../pull/3)

We are planning to change the mechanism to make link updating automatic

## How to update a monomer
1. Edit or recreate existing cif file
   - run [post_acedrg](https://github.com/MonomerLibrary/Ligand-Tools/tree/main/fix-groups) (see above) if recreated
2. Replace the file in the library
3. If any modification or link related to the monomer exists in list/mon_lib_list.cif, they may also need to be updated!
   - Otherwise they may become inconsistent with the updated monomer description

Example: [#20](../pull/20)