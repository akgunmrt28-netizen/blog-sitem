mkdir my-app && cd my-app
git init
echo "# my-app" > README.md
git add .
git commit -m "init"
git branch -M main
git remote add origin https://github.com/<kullanici-adi>/<repo-adi>.git
git push -u origin main
