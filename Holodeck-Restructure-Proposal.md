#### Summary

We have run into several roadblocks that necessitate changing how Holodeck is structured.

#### Issues
- We are currently unable to have automated builds and testing
- We have discrepancies and bugs introduced between versions of the Holodeck binary
- Tasks are opaque to the user and not easily customizable

#### Causes
1. Worlds are built in the Unreal Editor, which makes it difficult to audit changes (eg the UAV agent got moved, task is broken, etc)
2. There is no Holodeck Unreal project that contains all of the worlds. Instead we have vanilla Unreal projects that must be migrated to Holodeck manually when we want to release
3. Code is dependent on "what is already there" in a level - it assumes some things (agents, tasks) will be present in some levels and not others
4. There is no version control for the worlds

#### Proposed Solutions
1. **Add code to dynamically position the agents and tasks in the world on `.reset()`**

   [#93](../issues/93)
2. **Migrate the world project files to a `holodeck-engine-develop` project**

   All of the worlds should be put into one Holodeck project so that it can be build and cooked automatically. This would involve editing the worlds to allow agents and tasks to be dynamically configured and creating those configuration files.

   Since we can't distribute the assets, it would probably be best to do most of the development in a `holodeck-engine-develop` repo and when we release do code dumps into the public one and strip out the copyrighted stuff.
3. **Place the holodeck-engine-develop project into a Git LFS repository**
   
   Git LFS needs an LFS server to hold all of the large binary files that are tracked, this is separate from the Git server. We have two options
   

    1. Buy bandwidth from GitHub. 
       - The LFS repo needs to be private, since random users could easily eat up all of our bandwidth. 
       - We should investigate (1) how big the files for the worlds are and (2) how often they will need to be changed and trigger a lot. GitHub LFS pricing is ($5 a month)[https://help.github.com/articles/upgrading-git-large-file-storage/] for 50gb of bandwidth and storage, this might not be a terrible option. See [how GitHub calculates LFS bandwidth and storage](https://help.github.com/articles/about-storage-and-bandwidth-usage/)
    2. [Use the NAS as a Git LFS server](https://killring.io/post/synology-for-lfs/). 

       This would allow us to continue to use GitHub for pull requests, but use the NAS for the heavy bandwidth lifting. We would need to find out how to access the NAS outside of BYU's network. This would be very fast inside BYU's network though
4. **Split the worlds of the master project into different `.pak` files**
   
   See [#163](../issues/163). This will mean changing how assets are downloaded and stored.
