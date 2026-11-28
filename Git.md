# Using Git for the Algorithms and Data Structures lab

This file gives short guidelines on how to use Git for the
development of the Algorithms and Data Structures lab. Git is a mature and
feature-rich software versioning system; here we will briefly
mention only the features needed to complete what
the course requires, and students are invited to study the parts they are
interested in by reading the open source book [Pro Git][].


## Git configuration

Git should already be installed and ready to use on the machines you
will use for the lab. Before starting, only if you have
never done it before, you need to
give Git the data needed to track the [commits][commit] you will make. To
do this, open a terminal and run the following commands (in the following
  we assume that the user typing the commands is called Mario Rossi and has
  the email `mario.rossi@di.unito.it`):

```bash
git config --global user.name "Mario Rossi"
git config --global user.email mario.rossi@di.unito.it
```

We also suggest enabling colour output for the
results of git commands. To do this, use the following command:

```bash
git config --global ui.color true
```

## GitLab configuration

GitLab is the web platform adopted by the Computer Science Department to give
students the chance to collaborate via Git using an interface similar
to the one offered by the GitHub platform. The GitLab server offered by the department
is available at:

[https://gitlab2.educ.di.unito.it](https://gitlab2.educ.di.unito.it)

**Note**: The server gitlab.educ.di.unito.it is being decommissioned and must *not* be
used for new projects.

To create local copies of the repositories on GitLab, you
need to configure your machine so that it can access the
remote repository. Git allows accessing the remote repository both via ssh
and via https.

# Access via ssh (Dijkstra lab)

To set up access via ssh you need to create a pair of
cryptographic keys and add the public key to the ones accepted for your
user on GitLab.

To do this, go to your page on GitLab, click on the icon
of your profile (top right) and then on "Settings".

On the page that opens, click on "SSH Keys" and follow the on-screen
instructions (in particular, make sure you read the section that explains how to
[generate ssh keys](https://gitlab2.educ.di.unito.it/help/ssh/README).
Note: in GitLab there are two kinds of cryptographic keys that can be
uploaded. The generic key to access and change the repository, and a
"Deploy" key that can be used in "Continuous Integration" systems.
You need to follow the instructions to create the ones that are simply
called "SSH" keys.

# Access via https (Dijkstra and Von Neumann labs)

To access via https, you need to tell git to use the proxy of the
labs with the following command:

```
git config --global http.proxy 172.16.0.254:3128
```

## Cloning the project

Each of you has a user on an instance of the gitlab platform
hosted on the servers of the Computer Science Department. The platform can be
reached with a browser by opening the URL:
[gitlab2.educ.di.unito.it](gitlab2.educ.di.unito.it).

Once logged in, you can use the web interface to
create a personal copy of the repository you will work on. One member of each
group should go to the url:
  [https://gitlab2.educ.di.unito.it/drago/laboratorio-algoritmi-2021-2022](https://gitlab2.educ.di.unito.it/drago/laboratorio-algoritmi-2021-2022)
and click on the "Fork repository" icon.

By default, the web interface will suggest setting the permissions of the
created repository so that no other user can access it unless they
are explicitly a member of the repository's developer group.  Do *not*
change this setting, or your work may be cancelled
because someone copied its content.

Now add the group members *and the lab teachers* to the
project's development group with the "developer" role (you can find the option in the
Settings -> Members menus starting from your repository's page). The nicknames
of the lab teachers are "pozzato", "magro", "drago" and "micalizi".

Having a copy of the lab is not yet enough to
start working: you also need to create a copy local to
your machine. Each member of the working group should write down the access
string of the cloned repository: it is the string you can read on the page
of the repository you created; note that you can choose between access
via ssh and via https. Make a local clone on your machine by opening a
terminal and running the following command:

```bash
  git clone GIT_REPO_REF
```

where GIT_REPO_REF is the access string mentioned above.

*Note on https access:* the version of git installed in the labs requires
you to enter your login followed by the @ symbol right after the
protocol. As an example, here is the access string for the
repository proposed by the teachers (in your case you will have to
replace the URL with the one you wrote down earlier):

```
 git clone https://magro@gitlab2.educ.di.unito.it/drago/laboratorio-algoritmi-2021-2022
```

## Basic commands to work

Git will let you save your work and will keep the history of the various
versions you create, along with who made each
update. Here is a list of the main commands you will need to use:

- `status`: shows the state of the project. Files identical to the last saved
  version are not shown. Modified, deleted or new files are
  shown (with different colours if you enabled this option).

- `log`: shows a log of how the project evolved. If the project
  was cloned, the information will include the history of the
  original project.

- `add`: adds one or more files to the "staging area". The content of this
  area determines which changes will be part of the next commit. You
  must explicitly add all the files that were modified or
  created.

- `rm`: removes one or more files from the local copy and from the repository at the next commit.
You must explicitly add all the files that were deleted.

- `commit`: saves the state of the project.

- `pull`: fetches the state of the "remote" project associated with the current copy
  and merges it with the current copy.

- `push`: saves the changes made to the local repository by integrating them into the
  remote repository.

Example of a work cycle on the project repository:

```bash
git pull # make sure that the local copy is in sync with the remote one

... changes to the project files ...

git add <list of the modified files>
git commit -m "message describing the changes made"
git push # update of the remote copy
```


[Pro Git]: https://progit.org
[commit]: http://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository

## Updating your version of the project

The project provided by the teachers may change and improve. To
update your version to the latest one published by the teachers, you
need to proceed as follows. Open a shell and go to the
directory containing the local copy of your repository. We want
to do the following two operations (the order matters):

1. update our local copy from the teacher's copy;
2. update our remote copy (on GitLab) from our local
   copy.

Step 1: pull the teachers' project with the following
         command:

```bash
git pull git@gitlab2.educ.di.unito.it:esposito/laboratorio-algoritmi-2016-17.git master
```

Step 2: push your local version to your own GitLab
         repository:

```bash
git push
```

## Branching and Merging with Git

A branch is a line of development of a repository. Git makes it very
easy to work on several branches and to merge (i.e., combine)
what was developed in two different branches.

Using branches is very useful for several reasons, for example:
- it lets you not interfere with your colleagues' work; until I
  merge my changes into the "master" branch, the other colleagues
  can keep working as if I had not changed anything;
- it lets you work in a more "atomic" way: the main line of development
  is updated only when a feature is ready to be integrated;
- it lets you organise the work better; for example, many projects keep
  a "stable" branch (usually called master), a development one and one for
  the ideas they want to explore.

Before looking at the commands to create and change branches, it is useful to understand that
Git saves commits as files containing the pointer (usually just one, but
there can be more than one) to the "parent" commit together with some context
information (like the email of the committer and the commit message). A
branch is simply a "pointer" to a commit. In Git, unlike
other versioning systems, creating, changing and
deleting a branch consist in updating this pointer and
are therefore cheap operations.

Here is a list of the most useful commands to work effectively with branches.

When called without further arguments, `git branch` prints the list of
known branches:

```
$ git branch
```

produces an output similar to the following:

```
* branching
  master
  unity_tests
```

The output shown means that there are currently three branches and that the one in use is
"branching". The branch in use determines the content of the working directory. In
fact, when a branch is activated (the branch is "checked out"),
Git updates the working directory to reflect
the content of the last commit made on the activated branch. If this is not
possible (for example because the operation causes a conflict that would
lose changes not yet saved with a commit), Git stops the operation
with an error message. Another effect of a checkout is to move
HEAD so that it points to the current branch. This means that from this
moment on a commit will change the current branch rather than
the previous one.

As mentioned, to work on a particular branch you use the
"checkout" command followed by the name of the branch you want to activate. For example:

```
$ git checkout master
```

activates the 'master' branch and produces an output similar to the following:

```
M	Git.md
Switched to branch 'master'
Your branch is up-to-date with 'origin/master'.
```

the message tells us that the checkout was successful, but that the file
`Git.md` had been modified and was therefore copied into the working
directory in place of the one saved in the master branch. This
behaviour is useful when you start working on a particular branch and
realise along the way that the changes are bigger than
expected and that the work deserves to continue on a dedicated branch. In
this case, by creating a new branch and checking it out, we will find ourselves
with all the changes ready to be added to the next commit.

 If we want to check that the checkout was successful, we could
 use `git branch` again to see the state of the branches. Doing
 so we get the following result (the asterisk next to the
 master branch shows that, correctly, the active branch is no longer
 `branching`):


```
branching
* master
unity_tests
```

Now suppose we are working on a new project with three
commits. The command `git log --decorate --oneline --graph --all` shows the history
of the project, showing where HEAD is and which branches are active. In
particular, the `--graph` option tells git to show the graph of how
the history of the project evolved (git log uses a form of
ascii-art for this, where the `*` symbol is a commit and the symbols `/`, `\` and `|` are
used to show the forks in the history of the project). On
our test repository the command returns the following output:

```
* bbcbc23 (HEAD -> master) commit 2
* 59b95df commit 1
* 4f49020 initial commit
```

The output shows that three commits were made, that the master branch points
to "commit 2" and that HEAD is attached to the master branch. The strings of letters
and numbers next to the descriptions contain the first eight characters of the
sha1 signature of the commits: in Git each commit is identified by its sha1 signature, and
you can check out a particular commit by giving this code,
e.g. `git checkout 59b95df` would check out commit 1.
Now suppose we want to work on a feature and create a new branch with
the command:

```
git checkout -b feature1
```

We make a commit and get the following situation:

```
* f252716 (HEAD -> feature1) commit 3
* bbcbc23 (master) commit 2
* 59b95df commit 1
* 4f49020 initial commit
```

*Note*: the command `checkout -b feature1` combines in a single command the effect
of the commands `git branch feature1` (creates the branch `feature1`) and `git checkout
feature1`.

At this point the master branch has had no further commits and is therefore
directly connected to the 'feature1' branch. If we wanted to
merge master and feature1, Git would simply move the
'master' pointer so that it points to 'commit 3'. In this
case we say that the merge can be done as a 'fast forward'.

Instead of merging, let us assume that there is some work to do
on master. We leave what we are doing on feature1 on hold and
check out master, followed by a commit. We get the following situation:

```
* 884d3b5 (HEAD -> master) commit 4
| * f252716 (feature1) commit 3
|/
* bbcbc23 commit 2
* 59b95df commit 1
* 4f49020 initial commit
```

The output shows that feature1 and master both contain changes and
that a fast forward merge is therefore not possible. If at this point we wanted
to include the changes made in feature1 into the master branch, we could
use the command `git merge feature1`. This command will do
a 'three-way merge'. In particular, it will walk down the graph from the
current branch (master) and from the given branch (feature1) until it finds a common
ancestor (commit2). At this point it will try to merge the content of master, of
feature1 and of commit 2 and (if successful) it will create a new commit that will have
both master and feature1 as parents:

```
*   7464f65 (HEAD -> master) Merge branch 'feature1'
|\
| * f252716 (feature1) commit 3
* | 884d3b5 commit 4
|/
* bbcbc23 commit 2
* 59b95df commit 1
* 4f49020 initial commit
```

Note that feature1 is still at commit3, while the master branch has been
moved to point to the commit containing the merge. This is correct:
the merge included the changes of feature1 into master, while
feature1 stayed unchanged. Note anyway that at this point feature1
is directly connected to master and therefore a merge into feature1 would produce
a fast forward merge:

```
*   7464f65 (HEAD -> feature1, master) Merge branch 'feature1'
|\
| * f252716 commit 3
* | 884d3b5 commit 4
|/
* bbcbc23 commit 2
* 59b95df commit 1
* 4f49020 initial commit
```

## Resolving conflicts

If two branches both change, in different ways, the same portion
of a file, the merge will fail and report a conflict. Assume for
example that, unlike before, commits 3 and 4 introduced a
conflict in one of the project files. In particular, assume that the
developers were changing the 'swap' function, initially defined
as:

```java
/**
 * Swaps the element at index p1 with the element at index p2
 * @param array the array containing the elements
 * @param p1    position of the first element
 * @param p2    position of the second element
 */
void swap(ArrayList<T> array, int p1, int p2) {
  T tmp = array.get(p1);
  array.set(p1, array.get(p2));
  array.set(p2, tmp);
}
```

and that in the `feature1` branch the developer thought that the names of the
variables were too cryptic and therefore decided to change them as
follows:

```java
/**
 * Swaps the element at index p1 with the element at index p2
 * @param array the array containing the elements
 * @param pointer1    position of the first element
 * @param pointer2    position of the second element
 */
void swap(ArrayList<T> array, int pointer1, int pointer2) {
  T temporary = array.get(pointer1);
  array.set(pointer1, array.get(pointer2));
  array.set(pointer2, temporary);
}
```

while in the master branch the developer thought instead that it was
a good idea to save a few bytes of precious disk space and therefore
removed the javadoc comment and changed the definition as follows:

```java
void swap(ArrayList<T> a, int p, int q) {
  T t = a.get(p);
  a.set(p, array.get(p));
  a.set(p, t);
}
```

rightly, Git avoids taking part in the dispute about which style is
better and therefore, at merge time, it refuses to complete the operation,
printing the following message:

```
Auto-merging f1.txt
CONFLICT (content): Merge conflict in f1.txt
Automatic merge failed; fix conflicts and then commit the result.
```

Before aborting, Git changes the file containing the conflict by inserting
markers that show the conflicting portions. In this example, the
text of the swap function was replaced with:

```
<<<<<<< HEAD
  void swap(ArrayList<T> a, int p, int q) {
    T t = a.get(p);
    a.set(p, array.get(p));
    a.set(p, t);
=======
  /**
   * Swaps the element at index p1 with the element at index p2
   * @param array the array containing the elements
   * @param pointer1    position of the first element
   * @param pointer2    position of the second element
   */
  void swap(ArrayList<T> array, int pointer1, int pointer2) {
    T temporary = array.get(pointer1);
    array.set(pointer1, array.get(pointer2));
    array.set(pointer2, temporary);
>>>>>>> feature1
  }
```

These markers tell the user that the part between `<<<<<<< HEAD` and `=======` is
the "current" version (i.e., the one in the branch in use), while the
part between `=======` and `>>>>>>> feature1` is the version in the branch
`feature1`. To resolve the conflict you need to edit the file
choosing the part you want to keep (or merging
the two parts). In this case we will decide to keep the version in the
'feature1' branch and we will edit that portion of the file, removing the markers
added by Git and everything in the 'HEAD' part; at the end of the work
we will have replaced the text above so that it reads:

```
  /**
   * Swaps the element at index p1 with the element at index p2
   * @param array the array containing the elements
   * @param p1    position of the first element
   * @param p2    position of the second element
   */
  void swap(ArrayList<T> array, int pointer1, int pointer2) {
    T temporary = array.get(pointer1);
    array.set(pointer1, array.get(pointer2));
    array.set(pointer2, temporary);
  }
```

Once the file is saved, to resolve the conflict you need to make
a new commit containing the changes (to commit,
as always, we will have to stage the file with `git add` and then
commit with `git commit`).

The situation after the commit will be:

```
*   1e9a44d (HEAD -> master) Fixed merge conflicts
|\
| * c34dd0d (feature1) commit 3
* | 17e2067 commit 4
|/
* f4d7159 commit 2
* 37c00b7 commit 1
* fb39147 Initial import
```

*Note*: the process described above is partly automated by the command
`git mergetool`. When called, the command will open a graphical "diff" on each
of the conflicting files and, once all the conflicts are resolved, it will offer
a window to make the commit.
