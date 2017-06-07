# Introduction to Unix

This introduction to unix tutorial is based on <  >

Here, unix commands will be shown prefixed with a unix prompt character '%'.

## Files and directories


### File and directory paths

When you first login, you will be in your home directory.

To determine your current working directory, use the print working directory 'pwd' command:

    %  pwd

.

    /home/training

The root or base directory is '/', and the set of nested directories stemming from the root path are separated by '/' characters.

    /home
         /training


The current directory can be referenced as '.', and the parent directory can be referenced as '..' . You'll often see this notation being used in commands.

Your home directory can be referenced as '~'.


### Listing directories

List the files and directories located in your current directory by using the 'ls' command:

    % ls

The 'ls' command has many options to provide more information about the files and directories.  You can add the '--color' parameter so that it will color files and directories differently:

    % ls --color

You can generate 'long' listings like so:

    % ls -l

where you'll be able to see many attributes of each file (which we'll separately cover below), including permission settings, group ownership, file size, and the date it was created or last modified.

Certain files and directories may be hidden - essentially, any file or directory that begins with a '.' is hidden.  You'll recall above that '.' and '..' are special notations for current and parent directories.  You can reveal these hidden paths by listing all files with the 'ls -a' parameter invocation:

    %  ls -a

and you can combine parameters like so:

    % ls -al --color

By default, ls will list the files and directories in the current working directory (defined by 'pwd').  You can specify the directory to list files. For example, from any location on the file system you can list the files in your home directory like so:

    % ls ~

What would the following list correspond to?

    % ls ~/..

### Making directories

Create a directory by using the 'mkdir' command:

    % mkdir mydir

Now list your files to verify that the directory 'mydir' has been created (hint: use the 'ls --color' command)

### Changing directories

Use the 'cd' to change directories.  To enter the new 'mydir' directory, you would:

    %  cd mydir

Verify that you've changed directories (hint: use the 'pwd' command)


### Summary:

| Command | Action |
| ------- | ------ |
| ls      | list files and directories |
| ls -a   | list all files and directories, including hidden files |
| ls -l   | long listing of files and directories |
| ls --color | color files and directories differently |
| mkdir   |  make a new directory |
| cd 'dir' | change to directory 'dir' |
| cd ~    | change to home directory |
| cd ..   | change to the parent directory |
| pwd     | print current working directory |


## Operating on Files

### Copying files

The 'cp' copy command with syntax 'cp srcFile destFile' will copy the contents of srcFile to destFile.

To demonstrate this, we'll copy a file that already exists in our home area to our new 'mydir' directory.

>Check that you're currently in your 'mydir' directory (hint: 'use pwd'). If you're not currently in your 'mydir' directory, then be sure to cd to it (hint: 'cd ~/mydir' ).

    % cp ~/resources/science.txt .

The above command will copy the 'science.txt' file from our ~/resources (the 'resources' directory in our home directory '~') to our current directory ('.'), which should be 'mydir'.

Verify that the file has been copied (hint: use 'ls')

Create a backup copy of this file for safe keeping:

    % cp science.txt  science.txt.bak

Again, verify that you now see this new backup file in your current directory.

### Moving or Renaming Files

The 'mv' command is used to move (ie. relocate) or rename files or directories.  The syntax is 'mv src dest' where 'src' is the path of the source file or directory and 'dest' is the destination (new location or new name of the file or directory).

Create a 'backups' directory in your home area (hint: 'mkdir ~/backups') and move your science.txt.bak backup file to it for safe keeping.

    % mv science.txt.bak ~/backups

Note, the above command could have referenced the destination as '~/backups/' or '~/backups/.', and they all mean the same thing. The choice here is stylistic, and you'll often see paths specified in different ways.

Verify that the file has been relocated (hint: 'ls' and 'ls ~/backups')

Instead of 'science.txt.bak', perhaps we decide to name the file more simply as 'science.bak'. Rename the file using the 'mv' command like so:

    % mv ~/backups/science.txt.bak ~/backups/science.bak

Verify this filename changed.

### Removing files and directories

The 'rm' and 'rmdir' commands can be used to remove files and directories, respectively.

To demonstrate the use of rm and rmdir, let's first create a temporary directory and a temporary file. We'll do this like so:

    %  mkdir tmpdir
    %  cp science.txt tmpdir/tmpfile.txt

Verify that you've created this directory and that it contains the new file.

Now, remove this new 'tmpfile.txt' using the 'rm' command:

    % rm tmpdir/tmpfile.txt

Verify that this file no longer exists.

Remove this empty 'tmpdir' directory using the 'rmdir' command:

    % rmdir tmpdir

Verify it no longer exists.

It's important to note that 'rmdir' will only allow you to remove directories that are completely empty.  If any file (including a hidden file) exists, it will not let you.  For example, let's do the following, similarly to as what we did above, but we'll make the tmpfile.txt a hidden file by prefixing the file name with '.':

    %  mkdir tmpdir
    %  cp science.txt tmpdir/.hidden.tmpfile.txt

Verify that the directory and that the hidden file exists (hint: 'ls -a tmpdir/')

Now, try removing that 'tmpdir' using 'rmdir'

    % rmdir tmpdir

Did it work?  Unlikely...

To remove a directory and all its contents, including all nested subdirectories and their contained files, you can use the 'rm -r' command.

    % rm -r tmpdir

>Note, use of 'rm -r' is powerful and dangerous.  Be absolutely certain of what you're deleting with this command because once it's gone, it's gone, and a simple mistake can have serious consequences. So, be careful using this command, and be sure to back up important data in a safe place so if such a mistake does happen, you can gracefully recover from it.

### Examining the contents of a file

There are several ways to explore the contents of a file, and some are more interactive than others.

The simplest way is to just dump the contents of a file to the screen using the 'cat' (concatenate) command.

    % cat sciencetxt

Then, you can scroll the window to identify the content of interest.  This is *not* generally the best way to do this when you have large text files.

Instead, you can use a pager utility such as the 'more' or 'less' unix utilities.

Examine the file using 'more':

    % more science.txt

This will show you one page at a time, and you can press the space bar to go to the next page. Press 'q' to quit and return to the command prompt.

A more powerful tool than 'more' is 'less' (ironically enough).  Try viewing this document using the 'less' utility:

    % less science.txt

Here, you can use the space bar to go to the next page, but you can also scroll up and down in the document using the up/down arrow keys.


The 'head' and 'tail' utilities are useful for quickly examining the first or last lines of the file, respectively.

To view the first ten (default) lines of the file, run:

    % head science.txt


To view the last ten (default) lines of the file, run:

    % tail science.txt

If you have a specified number of lines that you want to view, use the '-n' parameter to indicate that number of lines to either head or tail. (ex.  'head -n5 science.txt')


### Searching the contents of a file

Several tools exist for searching contents of the file.

The enormously useful 'less' utility also enables you to search for content in the document.  Typing the '/' character will give you a search prompt within the 'less' application, and you can type in any text that you want to search, press enter, and it will bring you to the first occurrence of that search string in your file. Press 'n' to go to the next occurrence, and eventually hit the 'escape' key to exist the search.  Also, press 'q' to quit the 'less' application and return to the unix command prompt.

For example:

    % less science.txt

Search for the occurrence of the word 'science':

    /science

Press 'n' to go to the next occurrence.

Once you've had enough, hit escape to exit the search, and type 'q' to quit the 'less' application.


