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

# git commit -m"ye hai aaj ka hissab" ye likhne se git ne yha par ek check point bana diya hai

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
# git log --online
# git log --online --graph