This guide is for anyone who wants to publish a new package on vpackagist. It is primarily intended for application authors.

## How to submit an app

Package submissions are extremely welcome and the process is straightforward. Before submitting an app for inclusion on VPackagist, please follow the package requirements to ensure that it is technically and legally compatible with the VPackagist service. Once this has been done, you can submit the app for inclusion.

VPackagist is managed through a GitHub project, and app submissions take place as pull requests. To submit an app:

1. Fork the VPackagist repository on GitHub
1. Clone the fork: ```git clone --branch=new-pr git@github.com:your_github_username/vpackagist.git```
1. Create a new branch with your app’s name: ```git checkout -b your_app_name```
1. Add your app’s manifest to the branch, commit it and push the commit
1. Open a pull request against the new-pr branch on Github
1. Your pull request will then be reviewed by the VPackagist admins
1. Once your pull request has been approved, a new repository will be created for your application, containing your package VPackagist json. You will have write access for the repository. The VPackagist service then uses the manifest from your repository to continuously build and distribute your application on every commit.




