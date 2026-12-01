<p align="center">
  <img src="https://velog.velcdn.com/images/oneju/post/6651b080-93c9-4598-b7d0-fffb10305650/image.png" width="50%" />
  <br/>
  <br/>
  <strong>CodeRun is a coding-test platform where you can review each other's code.</strong>
</p>

🔗 Links
---
[Service demo video](https://youtu.be/ZAnQ6E89Z1s)

## 📍 Features
### **<U>1️⃣ A real-time online space</U> for users**
- Up to **10 users** can take a coding test together at the same time.
- Built a real-time web service with **Socket.io** on NestJS.
<div style="text-align: center">
    <img src="https://velog.velcdn.com/images/minpic/post/cff62225-8a59-4735-9af9-0ea271f816e5/image.gif">
</div>

### **<U>2️⃣ Study mode</U> and <U>Team mode</U>**

CodeRun offers two modes.

- **Study mode:** Everyone solves the same problem on their own, then reviews the code together.
<div style="text-align: center">
    <img src="https://velog.velcdn.com/images/oneju/post/739ab478-d694-4ebd-a540-f13e56f895a1/image.gif" >
</div>

- **Team mode:** Teams race to solve a set of problems, and the fastest team wins.
<div style="text-align: center">
    <img src="https://velog.velcdn.com/images/oneju/post/77e37515-ce5d-48a2-8306-33e505e45a75/image.gif" >
</div>
<br/>

### **3️⃣ Built-in IDE and code grading**

- Take coding tests **in the browser** with an integrated IDE.
- **Submit your code and get graded right away.**
- The IDE is built with the <U>CodeMirror library</U>.
- The grading service is built on the <U>JDoodle API</U>.

<div style="text-align: center">
   <img src="https://velog.velcdn.com/images/minpic/post/9e789421-dcca-479c-96f6-aada0e230378/image.gif">
</div>

### **4️⃣ Real-time collaborative editing**

- In Team mode, teammates can **pair-program** together.
- During reviews, everyone can **watch the code being written live**.
- Collaborative editing is built with the <U>Yjs library</U>.

<div style="text-align: center">
    <img src = "https://velog.velcdn.com/images/minpic/post/9f0af89a-0d9b-4f23-868a-4058837ae5aa/image.gif">
</div>

### **5️⃣ Shared real-time whiteboard**
- Use the **shared whiteboard** during reviews to make feedback more efficient.
- Draw out the parts that are hard to explain in words.

<div style="text-align: center">
    <img src = "https://velog.velcdn.com/images/minpic/post/ee9fd5e8-2c85-4cb6-97df-474f9c88feaa/image.gif">
</div>

### **6️⃣ Voice chat**
- 1:N voice chat is available in the waiting room and during reviews.
- In Team mode, each team has its own voice channel.

ℹ️ Project Info
---
**Organized by:** Krafton Jungle<br/>
**Duration:** Jul 7, 2023 – Aug 12, 2023<br/>
**Status (as of Sep 2023):** Refactoring in progress<br/>
**Team:** <br/>
<br/>
<img src="http://drive.google.com/uc?export=view&id=19YgRYi3Auyg82awPH__OxNvWCgbkHK0V" width="600" height="300">

🔨 Tech Stack
---

| Part | Stack|
| -------- | -------- |
| Frontend     |<img src="https://img.shields.io/badge/react-61DAFB?style=for-the-badge&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/typescript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"> <img src="https://img.shields.io/badge/socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white"> <img src="https://img.shields.io/badge/webRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white"> <img src="https://img.shields.io/badge/websocket-333333?style=for-the-badge&logo=websocket&logoColor=white"> <img src="https://img.shields.io/badge/styledcomponents-DB7093?style=for-the-badge&logo=styledcomponents&logoColor=white"> <img src="https://img.shields.io/badge/yjs-6DEB83?style=for-the-badge&logo=yjs&logoColor=white"> <img src="https://img.shields.io/badge/codemirror-D30707?style=for-the-badge&logo=codemirror&logoColor=white"> <img src="https://img.shields.io/badge/axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white">|
| Backend     |<img src="https://img.shields.io/badge/nestjs-E0234E?style=for-the-badge&logo=nestjs&logoColor=white"> <img src="https://img.shields.io/badge/JDoodle-3178C6?style=for-the-badge&logo=jdoodle&logoColor=white"> <img src="https://img.shields.io/badge/socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white"> <img src="https://img.shields.io/badge/webRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white"> <img src="https://img.shields.io/badge/websocket-333333?style=for-the-badge&logo=websocket&logoColor=white"> <img src="https://img.shields.io/badge/yjs-6DEB83?style=for-the-badge&logo=yjs&logoColor=white"> <img src="https://img.shields.io/badge/axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white">|
| Server     |<img src="https://img.shields.io/badge/aws EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white"> <img src="https://img.shields.io/badge/aws s3-569A31?style=for-the-badge&logo=amazons3&logoColor=white"> <img src="https://img.shields.io/badge/github actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"> <img src="https://img.shields.io/badge/mongodb-47A248?style=for-the-badge&logo=mongodb&logoColor=white"> |
| Collaboration Tools    |<img src="https://img.shields.io/badge/swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black"> <img src="https://img.shields.io/badge/figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white"> <img src="https://img.shields.io/badge/google sheets-34A853?style=for-the-badge&logo=googlesheets&logoColor=white"> <img src="https://img.shields.io/badge/notion-000000?style=for-the-badge&logo=notion&logoColor=white"> <img src="https://img.shields.io/badge/eslint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white"> <img src="https://img.shields.io/badge/prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black"> <img src="https://img.shields.io/badge/husky-567837?style=for-the-badge&logo=husky&logoColor=white"> |

🏗 Architecture
---
![Architecture](https://velog.velcdn.com/images/oneju/post/4fb1ed88-bee2-41cd-a0a1-7042ef6c4403/image.png)

🖌 Poster
---
![CodeRun poster](http://drive.google.com/uc?export=view&id=1nqHjKTU1G17TTYsS56Mbm1MWaJcRiQms)
