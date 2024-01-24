# Branching Model:
For the branching model we chose Git flow because it is easy to use and understand for beginners. This model can support multiple releases and features and it also supports a hot-fix scenario. It might not be the best for the agile way of working, but with it we can maintain an organized git repository. 

![branching model drawio](https://github.com/TheCareBears/Cear-Bear/assets/112810613/77bd6a3e-6491-45bb-b1f9-4b8ec17f5144)




# How to use
## Initialising

The first thing that you need to do is to initialise git flow, you can do that by going into your empty repository and typing:  **git flow init**.

For the setup of git flow we just went with the default naming so that it is recognizable by anyone.

This will create the **Develop** branch and as of now you will have the master/main branch and the develop branch.

## Branching

### Feature
If you want to create a new feature branch you will need to be on the **Develop** branch and type this command :  **git flow feature start feature_branch**, the "feature_branch" is a placeholder so you just put whatever you want there as the name of the feature branch.

This will create a new branch with the naming : feature/feature_branch.

After you are done with the branch you can use:  **git flow feature finish feature_branch**  to commit and push the feature into the Develop branch.
It will automatically change the branch to Develop after typing the command.

### Release

The release branch is used if you have more then 1 version to your application and it makes it easier to put something out that is working and then work oother features at the same time for the next version. Creating this branch starts the next release cycle, so no new features can be added after this point—only bug fixes, documentation generation, and other release-oriented tasks should go in this branch.

To create a release branch you need to be on the **Develop** branch and use:  **git flow release start 0.1.0**.
The 0.1.0 is a tag that can be changed to match your product version and to keep track of the releases.

After you are done with it you can merge it into main using: **git flow release finish '0.1.0'**
Just like before in the quotes you put the corresponding version.
This command will merge into **Main/Master** and **Develop** and will delete the release branch.

To check out a previous release branch you can use **git checkout tags/TAG_NAME**

### Hot-Fix 

The Hot-Fix branch is used to fix bugs from main/master. **The branch is forked directly from main/master** and it will be merged into Main/Master or Release with a new tag and on Develop. 

To create a new Hot-Fix branch you can use: **git flow hotfix start hotfix_branch** .
And to merge the branch after you finished you can use : **git flow hotfix finish hotfix_branch**.

## For more information you can refer to these links for more information:
- https://danielkummer.github.io/git-flow-cheatsheet/
- https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow


# Overall Flow: 

1. A **develop** branch is created from **main/master**

2. A **release** branch is created from **develop**

3. **Feature** branches are created from **develop**

4. When a **feature** is complete it is merged into the **develop** branch

5. When the **release** branch is done it is merged into **develop** and **main/master**

6. If an issue in main/master is detected a **hotfix** branch is created from **main/master**

7. Once the **hotfix** is complete it is merged to both **develop** and **main/master**

