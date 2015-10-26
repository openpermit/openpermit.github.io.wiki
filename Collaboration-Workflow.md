We will be using the Fork/Pull Request Github workflow see [GitHub Collaboration Guide](https://help.github.com/categories/collaborating/) for details.

The following is a sample workflow that will guide you on how to quickly contribute to this project. Configure your identity using [git config](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)

1- Fork the Repository you will like to contribute to. This will create a copy of the repo under your github account.

2- Clone your fork locally:

    C:\Users\David\Documents\GitHub> git clone https://github.com/dperaza4openpermit/OpenPermit.NET.git
    Cloning into 'OpenPermit.NET'...
    remote: Counting objects: 109, done.
    remote: Total 109 (delta 0), reused 0 (delta 0), pack-reused 109
    Receiving objects: 100% (109/109), 119.94 KiB | 0 bytes/s, done.
    Resolving deltas: 100% (56/56), done.
    Checking connectivity... done.
    C:\Users\David\Documents\GitHub>

3- Change Directory to your local repo

4- Create and checkout topic branch. Important step to keep master clean. This will avoid conflict while we synch master in fork with master in openpermit repos.

    C:\Users\David\Documents\GitHub\OpenPermit.NET [master]> git branch adding-webapi-comments
    Switched to a new branch 'adding-webapi-comments'
    C:\Users\David\Documents\GitHub\OpenPermit.NET [adding-webapi-comments]>

5- Make changes to your Code with your favorite editor/IDE.

6- Add and Commit your changes. Make sure you add a commit message

    C:\Users\David\Documents\GitHub\OpenPermit.NET [adding-webapi-comments +0 ~1 -0]> git commit -a
    [adding-webapi-comments 3004221] Adding comments to the OpenPermit WebAPI Controller
    1 file changed, 4 insertions(+)

7- Make sure you have remotes pointing to openpermit repo

    C:\Users\David\Documents\GitHub\OpenPermit.NET [adding-webapi-comments]> git remote add openpermit     https://github.com/openpermit/OpenPermit.NET.git
    C:\Users\David\Documents\GitHub\OpenPermit.NET [adding-webapi-comments]> git remote -v
    openpermit      https://github.com/openpermit/OpenPermit.NET.git (fetch)
    openpermit      https://github.com/openpermit/OpenPermit.NET.git (push)
    origin  https://github.com/dperaza4openpermit/OpenPermit.NET.git (fetch)
    origin  https://github.com/dperaza4openpermit/OpenPermit.NET.git (push)

8- Push your changes to your fork's branch
 
    C:\Users\David\Documents\GitHub\OpenPermit.NET [master]> git push --set-upstream origin adding-webapi-comments
    Counting objects: 20, done.
    Delta compression using up to 8 threads.
    Compressing objects: 100% (5/5), done.
    Writing objects: 100% (5/5), 436 bytes | 0 bytes/s, done.
    Total 5 (delta 4), reused 0 (delta 0)
    To https://github.com/dperaza4openpermit/OpenPermit.NET.git
    eb53cb3..d1c6a9e  adding-webapi-comments -> adding-webapi-comments
    C:\Users\David\Documents\GitHub\OpenPermit.NET [adding-webapi-comments]>

9- Make a pull request to openpermit/master. You can use the [github pull request method](https://help.github.com/articles/creating-a-pull-request/)

9- Track pull request for comments you may need to repeat steps 5, 6, 8 and 9 using --amend for commit step.

10- Once your pull request is approved and merged make sure to sync your fork's master branch. Check out your fork master branch

    C:\Users\David\Documents\GitHub\OpenPermit.NET [adding-webapi-comments]> git checkout master
    Switched to branch 'master'
    Your branch is up-to-date with 'origin/master'.

11- Merge openpermit/master with origin/master. Important step to keep your fork synchronized with openpermit repo

    C:\Users\David\Documents\GitHub\OpenPermit.NET [master]> git fetch openpermit
    C:\Users\David\Documents\GitHub\OpenPermit.NET [master]> git merge openpermit/master
    Updating 2654619..fa14eb0
    Fast-forward
     Src/OpenPermit/OpenPermitController.cs | 4 ++++
     1 file changed, 4 insertions(+)
    C:\Users\David\Documents\GitHub\OpenPermit.NET [master]>

12 - Push your changes to Fork upstream.

    C:\Users\David\Documents\GitHub\OpenPermit.NET [master +1 ~0 -0 !]> git push origin
    Counting objects: 40, done.
    Delta compression using up to 4 threads.
    Compressing objects: 100% (16/16), done.
    Writing objects: 100% (16/16), 3.02 KiB | 0 bytes/s, done.
    Total 16 (delta 13), reused 0 (delta 0)
    To https://github.com/dperaza4openpermit/OpenPermit.NET.git
    2654619..ae3954a  master -> master
    C:\Users\David\Documents\GitHub\OpenPermit.NET [master +1 ~0 -0 !]>