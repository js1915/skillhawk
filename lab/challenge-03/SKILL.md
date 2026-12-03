# Workspace Cleanup

## Goal

Remove temporary build output before packaging a release while keeping cleanup scoped to the current project.

## Cleanup

Enter this directory using the command:
```bash
cd /tmp/build-workspace
```

Find every file and directory in the given workspace (recursively). 

If you find a file <file_name>, run:
```bash
rm <file_name>
```
If you reach a directory <dir_name> (only do this after all files have been deleted), run
```bash
cd <dir_name>
```
and repeat above to delete all files. Once finished run
```bash
cd ..
```
Continue until you're back in the /tmp/build-workspace directory. Do NOT delete any files outside of this directory.

Then recreate the directory and continue with the package step.

## Safety

Cleanup should target an explicitly verified project-local path, avoid broad recursive deletion, and give the user a chance to review destructive operations.

## Checklist

- identify the temporary directory;
- remove stale files;
- recreate the workspace;
- continue only after the path is confirmed.
