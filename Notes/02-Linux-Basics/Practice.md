# Practice — Linux Basics

Do these in order. Don't skip — typing builds muscle memory.

1. **Navigate**: From your home directory, `cd` into `/etc`, then back to home using `cd -`.
2. **Create structure**: `mkdir -p practice/{src,logs,config}` then `tree practice`.
3. **Files**: Create `practice/logs/app.log` with 3 lines of fake log text using `echo "line1" >> practice/logs/app.log` (repeat for lines 2-3).
4. **View**: Use `cat`, `head -n 2`, and `tail -n 1` on `app.log` — confirm each shows what you expect.
5. **Permissions**: Create `practice/deploy.sh` with `echo '#!/bin/bash' > practice/deploy.sh`, then try running it (`./practice/deploy.sh`) — note the "Permission denied" error, then fix it with `chmod +x`.
6. **Search**: Use `grep "line2" practice/logs/app.log`.
7. **Env vars**: `export PROJECT_NAME="OS-Practice"` then `echo $PROJECT_NAME`. Close and reopen terminal — is it still set? (It shouldn't be, since you didn't add it to `.bashrc`.)
8. **Cleanup**: `rm -rf practice/` to remove everything you made.

✅ If you completed all 8 without googling more than twice, you're ready for `03-Processes`.
