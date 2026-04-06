# Local Development
This wiki page is useful to those wanting to further develop the exelang-site. It is also important to those who simply wish to, say, change some text.

## Setting Up
You'll need [git](https://github.com/git-guides/install-git) and [hugo](https://gohugo.io/installation/) on your computer. You can check that they are installed from the terminal.

```bash
git --version
hugo --version
```

Make sure to have cloned the repository somewhere on your system
```bash
git clone git@github.com:LAAC-LSCP/exelang-site.git
cd exelang-site
git checkout main
```

We also recommend using [VSCode](https://code.visualstudio.com/) as an IDE. It is free, lightweight and very customizable. It's particularly well-suited to development on Hugo since developing Hugo sites requires using a whole array of languages.

## Dependencies
Working with web you almost certainly will be using Node JS. Start by (1) installing the node version manager and install nodes, (2) installing project dependencies and (3) starting up the website locally.
1. **Install Node.js and npm:**
   - Use Node Version Manager (nvm): https://github.com/nvm-sh/nvm
   - Run `nvm install node` to get the latest version.

2. **Install Project Dependencies:**
   - In the root of the repository, run:
     ```bash
     npm install
     ```

3. **Run the Development Server:**
   - Start the Hugo and Webpack dev servers:
     ```bash
     npm run dev
     ```
   - The site will be served at http://localhost:1313/ and will watch for changes.

When you make changes to the code, e.g., in the `.md` files, they will be immediately reflected at http://localhost:1313/—hugo constantly watches for changes.

### Linting, Formatting, and Fixing
`npm run` runs some preconfigured scripts. We have some code quality scripts, which in particular make sure that things are formatted correctly. To ensure code quality, use the following npm scripts:

- **Lint JavaScript:** `npm run lint:js`
- **Lint SCSS:** `npm run lint:css`
- **Check formatting:** `npm run check-format`
- **Auto-fix issues:** `npm run fix`

The `fix` script will attempt to automatically fix issues in JavaScript, SCSS, and Markdown formatting using ESLint, Stylelint, and Prettier.

The same scripts are run when you push changes to the remote. It is possible (and standard practice) to block deployment based on the outcome of these checks, but I decided against it to make deployment even easier. I still recommend running `npm run fix` after you're happy with your changes.

### Basic Git
We have seen how to fetch the repository. Here are some more things:

1. Staging all your changes (this makes them ready to be committed)
```bash
git add .
```

2. Committing changes (this "saves" the changes)
```bash
git commit -m "my commit message"
```

3. Changing the commit message of the last commit
```bash
git commit --amend
```

4. Pushing your changes to main (this will automatically **deploy** your changes as well, assuming the code builds successfully)
```bash
git push origin main
```

5. Pushing your changes to a branch that isn't main (e.g., for doing a pull request)

```bash
git push origin local_branch_name:remote_branch_name
```

6. Seeing a log of changes (press 'q' to exit, use arrow keys to navigate)
```bash
git log
```

7. Undoing the last commit, but keeping your changes staged.
```bash
git reset HEAD~1
```

8. Undoing all unsaved changes **permanently**
```bash
git reset --hard HEAD
```

9. Check which changes have been made since the last commit. What is staged (green), what is unstaged (red)
```bash
git status
```

10. Get updates from GitHub
```bash
git fetch
```

Typically you would do nothing more than simply (1) change some code or markdown, (2) stage your changes, (3) commit and (4) push to main. You would probably run `git status` a few times during the process.