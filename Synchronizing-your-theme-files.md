You can synchronize files with Digital Experience File Sync with three commands: `dxsync run`, `dxsync pull`, and `dxsync push`.

### Synchronizing files automatically
The `dxsync run` command automatically synchronizes your workstation files with your server at intervals of time that you configure.

To synchronize and edit your theme in real time, run the dxsync run command, which uploads your changes periodically. You must leave the command line session open so that Digital Experience File Sync can continue to watch for changes. If you close the command line session, your files automatically upload when you next run the dxsync run command.

### Procedure
1. After you initialize the theme, run the following command in the directory that you initialized: 

     `dxsync run`
2. Edit your theme in your local directory.
3. When you are finished editing, close the command line session.