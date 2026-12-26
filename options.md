Since you have write access to the main public repository, the most seamless way to hide your work-in-progress code is to use a duplicated private repository for development.
Here is exactly how to set up this workflow:
## Step 1: Create a Private Mirror

   1. Create a brand new, empty private repository on GitHub.
   2. Clone your public repository to your local machine using the --bare flag:
   
   git clone --bare https://github.com
   
   3. Mirror-push the code into your new private repository:
   
   cd PUBLIC-REPO.git
   git push --mirror https://github.com
   
   4. Delete the local PUBLIC-REPO.git folder you just created. [1, 2, 3, 4, 5] 

## Step 2: Set Up Your Working Directory [6] 
Clone your new private repository normally to start working:

git clone https://github.com
cd PRIVATE-REPO

## Step 3: Link Both Repositories
Add the public repository as a second remote so you can easily push to it later. [7, 8] 

git remote add public https://github.com

## Step 4: Your Daily Workflow

* To collaborate and run CI/CD privately: Push your work-in-progress branches to your private repository (origin). You can open private pull requests inside this private repo to review code with your team. [9, 10, 11, 12] 
* To sync public updates: Keep your private repo updated with changes from the public main branch:

git pull public main

[13, 14] 
* To ship the final code: When your feature is completely finished, polished, and ready for the public, push it directly to the public repository:

git push public feature-branch

(You can then safely open a public pull request on the public repo, and no one will see the historical work-in-progress drafts).

If you would like to explore alternative options, let me know:

* Do you need your automated CI/CD tests to run on your work-in-progress branches before they go public?
* Would you prefer a solution using Feature Flags so you can merge directly into the public main branch without exposing the features to users?


[1] [https://www.hostinger.com](https://www.hostinger.com/au/tutorials/wordpress-version-control)
[2] [https://infrequently.org](https://infrequently.org/2021/07/worktrees-step-by-step/)
[3] [https://gist.github.com](https://gist.github.com/stufield/0720c5519b7950d9c336244dbca14a1f)
[4] [https://www.marcobehler.com](https://www.marcobehler.com/guides/git-splitting-repositories-removing-sensitive-data)
[5] [https://trufflesecurity.com](https://trufflesecurity.com/blog/securely-open-sourcing-on-github)
[6] [https://quizlet.com](https://quizlet.com/ca/929312010/linux-chapter-27-controlling-versions-with-git-flash-cards/)
[7] [https://www.dinkum.nl](https://www.dinkum.nl/software/git/)
[8] [https://24ways.org](https://24ways.org/2013/keeping-parts-of-your-codebase-private-on-github/)
[9] [https://github.com](https://github.com/cli/cli/issues/8152)
[10] [https://ludwigschneider.net](https://ludwigschneider.net/public-private-github-repo)
[11] [https://fullstackdecal.com](https://fullstackdecal.com/docs/Assignments/Vitamins/GitHub%20Intro)
[12] [https://dev.to](https://dev.to/arjun98k/mastering-git-the-essential-tool-for-every-developer-edi)
[13] [https://docs.publishing.service.gov.uk](https://docs.publishing.service.gov.uk/manual/make-github-repo-private.html)
[14] [https://www.linkedin.com](https://www.linkedin.com/posts/steev-kundukulangara_you-think-docs-as-code-is-for-developers-activity-7355807983659835392-N0ar)
