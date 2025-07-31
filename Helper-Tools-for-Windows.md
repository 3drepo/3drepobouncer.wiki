The recommended way to develop bouncer is to setup a local environment for each branch, this way different branches can target different versions of the dependencies.

A set of scripts are available [here](https://asitesol.sharepoint.com/:f:/s/3DRepoTeamFolder/EmLLzqrKFNRJrYp9YrF9bnkBN1jATlkkpsEmJFfvCpEsmw?e=Vla9kV).

Place these scripts inside a folder, alongside a checkout of 3drepobouncer. Start the appropriate script by double clicking to run jobs or open the appropriate IDE with all the correct variables in place for that branch. The scripts assume that the dependencies are in C:\3drepo\bouncer. This can be changed by updating all instances of that path.

That folder also includes pre-built dependencies for specific versions of bouncer. Extract the set of dependencies to C:\3drepo\bouncer.
