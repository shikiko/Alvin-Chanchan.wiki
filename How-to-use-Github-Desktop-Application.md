# Download Github Desktop Application
* Download Link
* https://desktop.github.com/
### How to use 
#### Sign in
* Go to `File`, `Options` and sign in with your Github credentails
#### Clone Repository
* Go to `File`, `Select Clone Repository` and add This Repo. Select your desired Local Path
#### Meanings of Push and Pull etc
* The git `push` command is used to upload local repository content to a remote repository. Pushing is how you transfer commits from your local repository to a remote repo
* The git `pull` command is used to fetch and download content from a remote repository and immediately update the local repository to match that content
* The git `fetch` command downloads commits, files, and refs from a remote repository into your local repo
#### Differences between Fetch and Pull
* When you `pull` Git tries to automatically do your work for you. It is **context sensitive**, so Git will merge any pulled commits into the branch you are currently working in. `pull` **automatically merges the commits without letting you review them first**. If you don’t closely manage your branches, you may run into frequent conflicts.
* When you `fetch`, Git gathers any commits from the target branch that do not exist in your current branch and **stores them in your local repository**. However, it **does not merge them with your current branch**. This is particularly useful if you need to keep your repository up to date, but are working on something that might break if you update your files. 

#### How to create your own branch
* Go to `Branch`, `New Branch`. 
* Enter the name of the branch and create based on `master`

#### How to commit
* On the bottom left of the client there is a `commit to BranchName`. You will be able to see the changes you have made to the file under `Changes` above. **Never commit to the master, only commit to your respective branch**

#### How to use Netbeans with Github
* Github only manages the change of files. Once you clone the repository, you are able to use any IDE you want to edit the files. All you need to do is commit everytime you completed something significant to somewhat _save_ your work