
git cd C:/Users/Public/Documents/Prones_IT120_Act1
git init
git touch Profile.txt Education.txt Background.txt Readme.txt Test.py
git commit -m "Initial commit with basic info"

git checkout -b Prones_B1
git add Profile.txt
git commit -m "Add additional info to Profile.txt"

git checkout master 
git checkout -b Prones_B2 
git add Education.txt 
git commit -m "Add additional info to Education.txt"

git checkout master
git checkout -b Prones_B3
git rm Test.py
git add Background.txt
git commit -m "Add additional info to Background.txt and removed Test.py"

git checkout master
git checkout -b Prones_B4
git rm Test.py
git add Readme.txt
git commit -m "Added git Commands to Readme.txt and removed Test.py"
