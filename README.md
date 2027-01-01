خب امروز روز اوله که اومدم اول یک repository to github ایجاد کردم 
به اسم learning-log

2.git config --global user.name"Melikamn
git config --global user.email "mofidnakhaeimelika@gmail.com"
git config --global init.defaultBranch main
برای اینکه داخل ریپازیتوری از طریق ترمینال پارد شیم این کار رو کردبم 

mkdir -p ~/projects/learning-log
cd ~/projects/learning-log
git init
code .
که بعدش اومدم تو vscode فایل readme رو درست کردم 


well what I have learn today ?
firt I wrote down this README.md file then i wrote:
git add README.md
git status learning log"
git commit -m "docs:start learning log"
git remote set-url origin https://github.com/Melikamn/learning-log.git
git push -u orgin main
git log --oneline
1- for get access to my github through access token :
git remote set-url origin https://github.com/Melikamn/learning-log.git
git push -u origin main


Day2:
well what we have learned today ?

1.first: what is pyproject.toml?
project ID (name , pythonm version, libraries)

2.second:what is .gitignore?
the things that git should not follow it 

3.
cd ~/projects
uv init py-foundations
cd py-foundations
ls -a 
code .

uv run main.py

git status
git add . 
git commit -m "chore: initialize project with uv "
git branch -M main
git remote add origin https://github.com/Melikamn/py-foundations.git
git push -u origin main

find src -type f -name "*.py"
cat pyproject.toml
uv run py-foundations

code src/py-foundations/__init__.py
git status

✅ .venv در لیست نیست، چون .gitignore جلویش را گرفته. پس با خیال راحت ادامه بده.

Untracked یعنی Git این فایل‌ها را می‌بیند ولی هنوز دنبالشان نمی‌کند. uv.lock هم باید commit شود.

اول در GitHub یک ریپوی خالی به اسم py-foundations بساز (بدون README و .gitignore)، بعد:

git add .
git status 
git commit -m "chore: initialize project with uv"

git branch -M main
git remote add origin https://github.com/Melikamn/py-foundations.git
git push -u origin main 
git log --oneline

پوشه‌ی .venv را روی GitHub نمی‌فرستیم. پس کسی که ریپویت را دانلود می‌کند، کتابخانه‌ها را از کجا می‌آورد؟

راهنمایی: به فایل‌های ls -a نگاه کن. 🔍  

سؤال .venv

جوابش را با آزمایش پیدا کن. ریپو را در یک پوشه‌ی دیگر دانلود (clone) کن، انگار آدم دیگری هستی:  
cd /tmp
git clone https://github.com/Melikamn/py-foundations.git
cd py-foundations
ls -a 
uv sync
ls -a 
 cd /tmp
lenovo@lenovo-LOQ-15IRX9:/tmp$ git clone https://github.com/Melikamn/py-foundations.git
Cloning into 'py-foundations'...
remote: Enumerating objects: 10, done.
remote: Counting objects: 100% (10/10), done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 10 (delta 0), reused 10 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (10/10), done.
lenovo@lenovo-LOQ-15IRX9:/tmp$ cd py-foundations
lenovo@lenovo-LOQ-15IRX9:/tmp/py-foundations$ ls -a
.   .git        pyproject.toml   README.md  uv.lock
..  .gitignore  .python-version  src
lenovo@lenovo-LOQ-15IRX9:/tmp/py-foundations$ uv sync
Using CPython 3.12.3 interpreter at: /usr/bin/python3.12
Creating virtual environment at: .venv
Resolved 1 package in 11ms
      Built py-foundations @ file:///tmp/py-foundations            Prepared 1 package in 21ms
Installed 1 package in 2ms
 + py-foundations==0.1.0 (from file:///tmp/py-foundations)
lenovo@lenovo-LOQ-15IRX9:/tmp/py-foundations$ ls -a 
.   .git        pyproject.toml   README.md  uv.lock
..  .gitignore  .python-version  src        .venv
lenovo@lenovo-LOQ-15IRX9:/tmp/py-foundations$ cd ~/projects/learning-log
code README.md
lenovo@lenovo-LOQ-15IRX9:~/projects/learning-log$ 

well do you think why we didnt send .venv?
بعد از clone پوشه‌ی .venv نبود و uv sync آن را از نو ساخت.

دلیلش

.venv را نفرستادیم، ولی دستور ساختنش را فرستادیم:

فایل	نقشش
.python-version	کدام نسخه‌ی Python
pyproject.toml	پروژه چه چیزهایی لازم دارد
uv.lock	دقیقاً کدام نسخه‌ی هر کدام


like cooking that you dont send food just  send recepie for anyone to cook for themself 
why we dont send .venv itself ?
1-cause it can be so massive 
2-and it depends on the system (roads and os )and usually it doesnt work on another computer
3-and whenever we want we can create it again 
