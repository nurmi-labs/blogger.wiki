## svn

R uses Apache Subversion.

Checkout the files from the SVN repository.

```
svn checkout https://svn.R-project.org/R/trunk/ R
````

Print a log entry.

```
svn log -r r84246 R
```

Print a log entry verbosely.

```
svn log -v -r r84215 R
```

Print the diff for a log entry.

```
svn log --diff -r r84150 R
```

Limit printing to N most recent log entries.

```
svn log --limit 4 R
```

The svn commands require an Internet connection.

[Subversion](https://subversion.apache.org/)
