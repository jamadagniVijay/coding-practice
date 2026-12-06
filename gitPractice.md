## Code 

# 1. Stage the new .gitignore file
git add .gitignore

# 2. Remove ignored files/folders from Git's index (keeps local files intact)
git rm -r --cached --ignore-unmatch __pycache__/ *.pyc venv/ .ipynb_checkpoints/ *.pkl .env

# 3. Verify that src/fraud_detection/, README.md, and requirements.txt remain tracked
git status

# 4. Commit the .gitignore and index cleanup
git commit -m "Add .gitignore and untrack Python/ML artifacts"
