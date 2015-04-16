This describes how to update OL3 gh-pages Documentation.

First check if your master folder is up to date using 

```git status```

```git pull```

Then switch to the gh-pages branch using :

```git checkout gh-pages```

And run the bash script 

```./build-pages.sh```

After a few seconds/minutes a message should warn you to add and commit your files

```git add .```

```git commit -m "Update doc version X.X.X"

If you are sure that you're ready to make the update

/!\ this will be directly merged to the gh-page /!\

```git push origin gh-pages```

If not you can browse the diff using 

```git diff origin/gh-pages```