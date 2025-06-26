Welcome to the komyuniti-web-app wiki!
while making bug fix, follow these steps:
✅ 1. Start from Main Branch

git checkout main
git pull origin main  # Make sure it's up to date
✅ 2. Create a New Bug-Fix Branch

git checkout -b bug/fix-some-issue
Creates and switches to a new branch from main

✅ 3. Make Your Code Changes
Edit your files

Save the changes

✅ 4. Check What Changed

git status
✅ 5. Stage the Changes

git add .
Or add specific files:


git add file_name.py
✅ 6. Commit the Changes

git commit -m "Fix: corrected login redirect bug"
✅ 7. (Optional but Recommended) Pull Latest Changes from main Into Your Branch

git pull origin main --no-edit
Helps prevent merge conflicts later.

✅ 8. Push Your Branch to GitHub

git push origin bug/fix-some-issue
✅ 9. Create Pull Request on GitHub
Go to [your repo](https://github.com/akshay56789/komyuniti-web-app)

You’ll see a banner:
"Compare & pull request"

Make sure the PR is:
base: main ← compare: bug/fix-some-issue

Add a title and description

Click "Create pull request"

✅ 10. After Merge: Clean Up (Optional)
Delete local and remote bug-fix branches:


git branch -d bug/fix-some-issue
git push origin --delete bug/fix-some-issue✅ 1. Start from Main Branch
bash
Copy
Edit
git checkout main
git pull origin main  # Make sure it's up to date
✅ 2. Create a New Bug-Fix Branch

git checkout -b bug/fix-some-issue
Creates and switches to a new branch from main

✅ 3. Make Your Code Changes
Edit your files

Save the changes

✅ 4. Check What Changed

git status
✅ 5. Stage the Changes

git add .
Or add specific files:


git add file_name.py
✅ 6. Commit the Changes

git commit -m "Fix: corrected login redirect bug"
✅ 7. (Optional but Recommended) Pull Latest Changes from main Into Your Branch

git pull origin main --no-edit
Helps prevent merge conflicts later.

✅ 8. Push Your Branch to GitHub

git push origin bug/fix-some-issue
✅ 9. Create Pull Request on GitHub
Go to [your repo](https://github.com/akshay56789/komyuniti-web-app)

You’ll see a banner:
"Compare & pull request"

Make sure the PR is:
base: main ← compare: bug/fix-some-issue

Add a title and description

Click "Create pull request"

✅ 10. After Merge: Clean Up (Optional)
Delete local and remote bug-fix branches:


git branch -d bug/fix-some-issue
git push origin --delete bug/fix-some-issue
