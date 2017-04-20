### **Git bash**

**1. 로그인**


`git config --global user.name "~"`


`git config --global user.email "~"`


**2. 저장소에 파일 올리기 (처음에만..)**


`git init`


`git add .`


`git commit -m "메세지"`


`git remote add origin ~~저장소 주소~~`


`git push -u origin master`

**3. 다운 받기**


`git clone ~~저장소 주소~~`

**4. 컴퓨터에서 수정 후 재 업로드 하고 싶다면?**


`git add .`


`git commit -m "메세지"`


`git push -u origin master`

**5. 최신 소스받기 (수정된)**


`git pull`