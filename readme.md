# code
https://github.com/pleabargain/epub-converter


pip install pipreqs

pipreqs --encoding utf-8 "./"


pip install -r requirements.txt

# credits
Thanks to :

https://gist.github.com/robmcelhinney/b16f7db3a31330bb8d342c7ae03435b2



# goal

Simple UI for processing EPUB to text. I used tkinter.

It works. :)

# motivation

I've got lots of EPUB but I hate searching through HTML code for the text I want.



## Security reminders for contributors

Please follow these practices so this repository stays safe to share:

- **Never commit secrets.** API keys, tokens, passwords, private keys, certificates and service-account files do not belong in git.
- **Keep real values in a local `.env` file** that is listed in `.gitignore`. Commit only a `.env.example` with placeholder values.
- **Check `.gitignore` before your first commit** so env files, keys, virtual environments (`venv/`, `env/`), `node_modules/` and logs are never staged.
- **Treat any committed secret as compromised.** Revoke or rotate it at the provider straight away. Deleting it in a later commit does not remove it from git history.
- **Scan for secrets before you push.** Run a scanner such as Betterleaks or Gitleaks locally, or as a pre-commit hook or CI step.
- **Review what you are about to commit** with `git status` and `git diff --staged`.
- **Use separate, least-privilege keys** for development and production, and prefer environment variables or a secrets manager.
