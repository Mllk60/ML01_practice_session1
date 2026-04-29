# ML01_practice_session1
git clone https://github.com/Mllk60/ML01_practice_session1.git
cd ML01_practice_session1_2.0
git checkout -b feature/new-feature
# faire les modifications
git add . 
git commit -m "Implement new feature"
git checkout main
git pull origin main
git checkout feature/new-feature
git rebase main          
git push origin feature/new-feature