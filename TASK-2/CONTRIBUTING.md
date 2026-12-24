# Make your first pull request

You’ll need a GitHub account and Git installed on your computer.

## 1. Fork the repository

On the [challenge repository](https://github.com/jitacm/15-DAYS-DEV-CHALLENGE-TASKS), click **Fork**, select your account and click **Create fork**. Keep the name `15-DAYS-DEV-CHALLENGE-TASKS`.

## 2. Clone your fork

Open a terminal. Replace `your-username` with your GitHub username.

```bash
git clone https://github.com/your-username/15-DAYS-DEV-CHALLENGE-TASKS.git
cd 15-DAYS-DEV-CHALLENGE-TASKS
```

## 3. Create a branch

```bash
git checkout -b add-my-name
```

## 4. Add your entry

Open [TASK-2/Contributors.md](Contributors.md) in your local text editor. Add one line at the end of the list and save the file.

```markdown
- [Your Name](https://github.com/your-username) | Python
```

Use your preferred public name, GitHub username and favourite programming language. Your entry will be public. Leave everyone else’s entries unchanged and only add yourself once.

## 5. Commit and push

```bash
git add TASK-2/Contributors.md
git commit -m "Add my name to the contributor list"
git push -u origin add-my-name
```

## 6. Open a pull request

1. Visit your fork on GitHub and click **Compare & pull request**.
2. Check that the base is `jitacm/15-DAYS-DEV-CHALLENGE-TASKS` on `main` and the source is your fork’s `add-my-name` branch.
3. Check that only your line was added. Give the request a title like “Add Ashutosh to the contributor list”.
4. Click **Create pull request**.

Your pull request is your submission.

If a maintainer asks for changes, edit the same branch, commit and push again. Your existing pull request will update automatically.
