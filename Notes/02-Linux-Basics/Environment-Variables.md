# Environment Variables

## What is it?
Key-value pairs available to every process in your shell session — used for configuration (API keys, paths, modes) without hardcoding values into code.

## Why care?
Every real app uses env vars: database URLs, secret keys, `NODE_ENV=production`, `PATH` for finding executables. Misconfigured env vars are a top cause of "works on my machine" bugs.

## Basic usage
```bash
echo $HOME                 # print a variable
export MY_VAR="hello"       # set a variable for this session
echo $MY_VAR
unset MY_VAR                # remove it
env                          # list all env vars
printenv PATH                # print one variable
```

## PATH — the most important one
`PATH` tells the shell where to look for executable commands.
```bash
echo $PATH
# /usr/local/bin:/usr/bin:/bin:...
```
If `command not found`, it's often because that program's folder isn't in `PATH`.

## Persisting variables
`export` only lasts for the current session. To make it permanent, add to `~/.bashrc` (or `~/.zshrc`):
```bash
echo 'export MY_VAR="hello"' >> ~/.bashrc
source ~/.bashrc     # reload without restarting terminal
```

## .env files (app-level convention)
Most projects use a `.env` file + a library (`dotenv` in Node, `python-dotenv` in Python) to load secrets without exporting manually:
```
# .env
DATABASE_URL=postgres://localhost/mydb
API_KEY=abc123
```
**Never commit `.env` files to git** — add to `.gitignore`.

## Practical example
```bash
export NODE_ENV=production
node app.js       # app reads process.env.NODE_ENV inside code
```
