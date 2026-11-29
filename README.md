# SpendWise

## Project Description

SpendWise is a personal budgeting web application that helps users track their monthly spending. It began as a responsive dashboard shell built with HTML and CSS, then gained JavaScript so users can set a monthly budget, add and delete expenses, filter them by category, and see totals, feedback messages and a progress bar update instantly.

**Main features:**

- Sidebar navigation, header and six category cards (Food, Transport, Rent, Entertainment, Savings, Utilities)
- Monthly budget, total spent and remaining balance, with feedback that changes as spending grows
- Forms to set a budget and add expenses, with input validation
- Expense list with delete buttons and a category filter
- Responsive layout that collapses to a single column below 768px
- Card hover and keyboard-focus animations (200ms)
- Dark theme that follows the user's system setting

## Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure and forms |
| CSS3 (Grid, Flexbox, custom properties, media queries) | Layout, theme, dark mode and responsiveness |
| JavaScript (ES6) | Arrays, loops, conditionals, DOM manipulation and event listeners |
| Git | Version control |
| GitHub | Code hosting and repository |
| Netlify | Deployment and continuous deployment |
| VS Code | Code editor |

## GitHub Repository Information

- **Repository name:** spendwise-dashboard
- **Repository URL:** https://github.com/bakaridris6917-ux/spendwise-dashboard
- **Visibility:** Public
- **Main branch:** `main`

### Project Structure

```
spendwise-dashboard/
├── index.html
├── style.css
├── script.js
├── netlify.toml
└── README.md
```

## Live Netlify Website URL

🔗 **https://starlit-platypus-468f9a.netlify.app/**

## Deployment Process Summary

1. **Prepared the project:** placed `index.html`, `style.css` and `script.js` at the root of the project folder, used lowercase file names with no spaces, and checked that all links between files work.
2. **Created a public GitHub repository** named `spendwise-dashboard` and pushed the project to the `main` branch using Git (`git add`, `git commit`, `git push`).
3. **Connected the repository to Netlify:** signed in to Netlify with GitHub, chose **Add new site → Import an existing project → GitHub**, and selected the `spendwise-dashboard` repository.
4. **Configured the build:** since this is a static site, the build command is left empty and the publish directory is the project root.
5. **Deployed the site** and checked that Netlify generated a live URL.
6. **Renamed the site** in **Site configuration → Change site name** to a meaningful name related to the project.
7. **Tested continuous deployment:** made a visible change, pushed it to GitHub, and confirmed that Netlify automatically rebuilt and updated the live site.
8. **Final testing:** opened the live site and confirmed that the styles, script, forms, buttons, responsive layout and dark theme all work, with no errors in the browser console.

## Challenges Encountered During Deployment

- **Push rejected ("fetch first"):** GitHub had commits that my computer did not have, so `git push` failed. I fixed it by running `git pull --rebase origin main` before pushing.
- **Merge conflict in `script.js`:** while rebasing, Git stopped because two versions of `script.js` conflicted. I kept my newer version with `git checkout --theirs script.js`, then ran `git add` and `git rebase --continue` to finish.
- **Mixing up project versions:** the same project held both a prompt-based script and an interactive script, which could break the page. I learned to check that `index.html` and `script.js` match each other before committing.
- **Case-sensitive file names:** servers treat `Style.css` and `style.css` as different files, so I kept every file name lowercase and checked that links match exactly.

## Lessons Learned

- Pull before you push, so local and remote history stay in sync.
- A merge conflict is normal. Read the file, choose the correct version, then continue the rebase.
- Netlify's continuous deployment means every push to `main` updates the live site automatically, so I should test my changes before pushing.
- Always test the deployed site, not just the local copy, because file paths and names can behave differently on a server.
- Small, clear commit messages make it easier to track what changed and why.
- Keeping HTML, CSS and JavaScript in separate files makes the project easier to maintain and deploy.

## Author

Abubaka Mohamed