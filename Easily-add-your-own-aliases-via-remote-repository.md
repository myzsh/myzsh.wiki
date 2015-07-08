# Easily add your own aliases via remote repository

Create a new repo at your git provider of choice. (I used bitbucket because I wanted a free private repo).


```
mkdir my-aliases
cd my-aliases
git init
git remote add origin git@service.tld:user-name/repo-name.git
mkdir modules/my-aliases
vi modules/my-aliases/my-aliases
```

Paste this to get you started (or add your own aliases in)

```
alias gs="git status"
```

Now add these files, commit, and push the changes to your repository.

```
git add .
git commit -am "initial commit"
git push origin master
```

Now you can easily add your aliases to myzsh by adding a remote:

```
myzsh remote add git@service.tld:user-name/repo-name.git
```

You should see output similar to this:

```
Adding repo git@service.tld:user-name/repo-name.git as a remote
Cloning into 'repo-name'...
remote: Counting objects: 5, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 5 (delta 0), reused 0 (delta 0)
Receiving objects: 100% (5/5), done.
Checking connectivity... done.
```

Now open up your ```~/.zshrc``` file and add your remote to the ```EXTRA``` list.

Now you are ready to reload myzsh. You can close your terminal and open a new one, or simply run ```source .zshrc```.

Once you have reloaded myzsh you should be able to run ```gs``` and it should output the same as ```git status```.

Go forth and alias!