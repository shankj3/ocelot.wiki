# During Builds 

### Environment Variables
|  Env Name  | Significance | 
| --- | --- |
| `GIT_HASH` | Long git hash corresponding to what commit is being built  | 
| `BUILD_ID` | ID given to build by Ocelot |  
| `GIT_HASH_SHORT` | Short hash (first 7 characters)  |  
| `GIT_BRANCH` | Which branch this build corresponds to |
| `WORKSPACE` |  Location where repository will be cloned for the duration of the build process |
| `GIT_PREVIOUS_SUCCESSFUL_COMMIT` |  Hash of the last commit that was successfully built on the branch that is being built. If the branch was never built or a build has never been successful, this variable will be empty  |