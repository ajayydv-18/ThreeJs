## step1        
# install git and run these codes

# C:\Users\dell>git config --global user.name "ajay"
# C:\Users\dell>git config --global user.email "ajayydv7767@gmail.com"
# C:\Users\dell>git config core.editor "code --wait"
# C:\Users\dell>git config --global core.autocrlf "input"
# C:\Users\dell>git config --global -e


# step2 making git available on your project
# --> go to terminal of vs code and write git init 

## 3 stages hoti hai
# 1.UNTRACKD=git ko nahi pata ki koi file hai  jise manage krna hai
# 2.ADD/STAGED=git ko pata hai ki aisi kuch files hai par git unko abhi bhi mange nahi kar rha hai
# 3.Commited=>git ko pata hia kon kon si files hai aur git unko manage kar rha hai;

# step3:
# adding checkpoints to store versions of youyr code every time u chnge something and try to go to previous version u can go there

# git add filnename -ye krne se git aapka project manage karne laga hai

# git commit -m"ye hai aaj ka hissab" ye likhne se git ne yha par ek check point bana diya hai.jaise hi changes commit ho jate hai git ko ye ek nayi fie lagti hai

# git status unhi file ke baare me batata hai jo cimmit nahi hai ya commit hone ke baad modifid hui hai

# april 18 ka hisab ye jaise hi likhoge ek M ka tag dikhai dega phir se aapko isko add krn hai aur phir se commit krne se update ho jaeg a

# ye command run krte hi aapko pata chal jaga ki kitne check points hai
# git log --oneline

# apko ek hi baar git init krna hota hai aur changes ke baad stage krna hota hai and chnages ko commit krna hota hai

## agar aap chahte ho ki git ake files ko trck a kre to wha par ek file aat i hai jiska naam hai .gitignore iske aanadar kisi bhi file ka naam likh doge to usko git track nahi karega


## going back to previous saved points
# source control pe jaake aap kar skte ho ye sab


###### lecture3 ######

## jab bhi hum koi naya folder banate hai git ko kuch bhi pata nahi hota hmare folder ke baare mein to ek command likhte hai git init isko likhne se hmare git ko persmission mil jaati hai ki wo us files me tracked untracked modifies and saved checkpoints bana skta hai

## aap kisi moment par ye check kar skte ho ki aapke pass konsi file kis stage me hai, kitne saved points hai 

# git status -s
# ?? ka matlab hai untracked files
# A-tracked
# git log --oneline
# git log --oneline --graph:- branching ke samay batata hai ki rasta kaise kaise tota tha

## git log batata hai saari commit histories aur git status batata hai commit ke pehle aur baad ki files ko




###### BRANCHING #######
# hum apne main code ka ek copy bana ke kisi aur ko de skte hai aur agr usme kuch change hua to main wali me kuch bhi reflect nahi hoga ise hi kehta hai branching
## man lo hamare main fiule me 32 line sko code hai aur agar hum uske copy ko shivam ko dete hai ar usne usko test kiya aur wo acche se work kar rhi hai to main me usko add kr dete hai aur jo copy tha usko delete ar dete hai ab hamar amain 132 line ki hai

# how to do branching git branch name
## branches janai hai ki kitne branches hai to type git branch * main matlab hai hum abhi main branch par hai

## agar doosre branch par jana hai to use git switch feature/nav

## new branch mein cheezo ko add kar k commit krne ke baad hi aagr aap main mein change hote ho to cheeze jo us brnach me ki gyi thi yha nahi dekhne ko milegi

## ab branching ko kaise merge krte hai wo dekhna hai

# merge krne ke liye aapko kisi bhi main branch par rehna jarrori hai-----> git merge feature/nav apko merge kar ke de dega

## dikkat wha aati hai jaha dono main aur uske branch mein same line of codes ho aur hum 
## conflict ka message aaega
## accept current change accept incoming chnage accept both chnages and compare chnages ka option rhega 
## koi accept kariye uske baad add ke phir se commit krna padega

## upar wali merge ko kehte hai three way merge
# head hme batata hai ki abhi hum kha hai

## there are two types of merging 3 way merging and fast forward merging 

## 3 way merging me hum naya commit banate hai jha copy wale aur original ko store krte hai

## fast forward merging min hum jo copy tha usi ko hum head bana dete hai kaam khatam ho jata hai

## branch ka deletion git branch -d branch name

#### STASHING ####
# jab aap kisi branch se doosri branch me jaate ho bina change sko commit kiye to git kehta hai ki changes ko save kar lo nahi to delete ho jaenge agar hum chahte hai ki wo delete na ho to as a draft save hoone k liye we use stashing

## git stash wo changes delete nahi hue hai git unko memeory mein rakh rh ahi

## changes wapas chahiye to git stash apply 
## stash ko delete krna hai to use git stash clear

## git switch -C branch name branch bana ke shift kar dega



#### collboration on github ####
# main banda folder and initial files banaega
# ab usse github par daal de
# collaborators add kro

# saare bande us repo se cloning karnege
# [very important] apni branch create karenge
# apna code usi branch mein likhenge
# complete hone par commit kar denege aur push kar de
# inform kare teammate ko about commit
# merger fetch karega code aur wo push akr degagit init

