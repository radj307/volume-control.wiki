# How to Download Artifacts

1. From the **Actions** tab, click on the **Generate Release** workflow in the sidebar & find the latest run.
   ![image](https://github.com/radj307/volume-control/assets/1927798/e99fa963-6c27-47b6-9239-0bb2d9b897c1)  
2. Scroll down to the **Artifacts** section, and click on the name of the artifact you want to download.  
   Each artifact corresponds to a different file included in releases of Volume Control.  
   ![image](https://github.com/radj307/volume-control/assets/1927798/18927a75-a421-4e4b-bc4d-22dcd263fe1d)
3. Extract the archive to find the executable/SDK.

# What are Artifacts

You may have noticed on the Releases page that all of our releases are created by *Github Actions*, and not a developer:  
![image](https://github.com/radj307/volume-control/assets/1927798/d14b99f9-bbcc-4405-9ba3-da8928f17c59)  
This is because we use Github actions workflows to compile the application & create new releases. Artifacts are just `.zip` archives created during a github actions workflow run. You can read more about them in the github actions [artifacts documentation](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts).

In Volume Control's case, these archives are automatically downloaded during the workflow run, then uploaded as assets to a new draft release. Many of these drafts don't end up being published if we find a bug while testing them, or if we just want to add more features before publishing it. For this reason, the version numbers reported by these builds may be inaccurate.