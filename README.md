# Win99play
# 1️⃣ Git initialize
cd /path/to/Win99play   # Replace path with your project folder
git init

# 2️⃣ Ignore unnecessary files
echo "node_modules/" > .gitignore
echo ".env" >> .gitignore
echo "dist/" >> .gitignore
echo "build/" >> .gitignore
echo ".DS_Store" >> .gitignore

# 3️⃣ Add all files and commit
git add .
git commit -m "Initial commit - Win99Play starter"

# 4️⃣ Link to GitHub repo
git branch -M main
git remote add origin https://github.com/ankitkachhapx22-png/Win99play.git

# 5️⃣ Push to GitHub
git push -u origin main

cd client

# 1️⃣ Install dependencies
npm install

# 2️⃣ Install gh-pages package
npm install --save-dev gh-pages

# 3️⃣ Add deploy script in package.json (copy into scripts)
# "scripts": { "dev": "vite", "build": "vite build", "preview": "vite preview", "deploy": "gh-pages -d dist" }

# 4️⃣ Build the frontend
npm run build

# 5️⃣ Deploy to GitHub Pages
npm run deploy
