Welcome to the oceananigans-coupled-global wiki!

## Starting a new project on Grace
1. clone the repository into your `/project` directory
2. sym link the directory to `/scratch`
3. setup your `env` file. You may need to add your own ECCO credentials
4. source your env file: `source ./env`
5. start an interactive session on a compute node: `salloc --partition=devel --mem=15G --time=2:00:00 --cpus-per-task=2`
6. load julia: `module load  Julia/1.11.4-linux-x86_64`
7. Make sure you are in the directory with the `Project.toml` file
8. run julia: `julia`
9. Then press `]` to put you into the package environment
10. Activate the environment: `activate .`   (note: the dot at end is important)
11. Now run `instantiate` so all packages build in the `JULIA_DEPOT_PATH` defined in `env` file.
12. Now run `precompile`. This may not be necessary
13. click `delete` and then `exit()` to quit julia.