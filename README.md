![Kasireddy Rajesh Kumar Reddy • AI and Data Science](./profile.svg)

<p align="center">
  <a href="#projects"><strong>Projects</strong></a> &nbsp; · &nbsp;
  <a href="#motion-challenge"><strong>Try a vision challenge</strong></a> &nbsp; · &nbsp;
  <a href="#toolbox"><strong>Toolbox</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/rajesh-reddy-26609731b/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="mailto:rajeshkumarreddykasireddy5@gmail.com"><strong>Email</strong></a>
</p>

## Hi, I’m Rajesh 👋

I’m studying **Artificial Intelligence and Data Science** at **Amrita Vishwa Vidyapeetham, Coimbatore** (B.Tech, 2024–2028). I build computer vision systems in Python and web applications in Java and Spring Boot.

**What can we learn by looking at a neighbor?** My robot detects motion by comparing each camera frame with the previous one. My Bluetooth network model learns about each device from the devices around it.

## Projects

<details open>
<summary><strong>🤖 Burglar Alarm Robot</strong> &nbsp; · &nbsp; Computer vision &amp; robotics</summary>

How can a robot spot movement with a single camera? In a Gazebo simulation, a TurtleBot3 publishes frames to `/camera/image_raw`. My ROS 2 node compares consecutive frames, draws boxes around moving regions and triggers an alert.

**Python · OpenCV · ROS 2 Jazzy · Gazebo**

[Explore the robot and setup guide](https://github.com/rajeshreddy021/Burglar-Alarm-Robot-ROS2-Gazebo) · [Try the webcam version](https://github.com/rajeshreddy021/Burglar-alarm-app)

</details>

<details>
<summary><strong>💬 Interview Judge</strong> &nbsp; · &nbsp; Java &amp; Spring Boot</summary>

I built a web app where interviewers can upload résumés, review candidate scores and track interview performance. Spring Security handles access, and MySQL stores candidate records.

**Java · Spring Boot · Spring Security · MySQL · JavaScript**

[Explore Interview Judge](https://github.com/rajeshreddy021/AI-Interview-Judge-System)

</details>

<details>
<summary><strong>⚖️ AI Judge</strong> &nbsp; · &nbsp; Natural language processing</summary>

Can the wording of a legal case report help predict the outcome? I cleaned the reports, converted the text into TF-IDF features and trained a random forest classifier. The model reached about **82% accuracy** in our project evaluation.

**Python · scikit-learn · TF-IDF · Random Forest**

</details>

<details>
<summary><strong>📡 Bluetooth networks without base stations</strong> &nbsp; · &nbsp; Graph neural networks</summary>

I represented Bluetooth Low Energy devices as nodes and their connections as edges. I implemented GraphSAGE to combine information from neighboring devices and evaluated the model for network optimization.

**Python · GraphSAGE · Bluetooth Low Energy**

</details>

[Browse my public repositories →](https://github.com/rajeshreddy021?tab=repositories)

## Motion challenge

A person walks into the robot’s camera view, then stands perfectly still. Once the image stops changing, **what happens to the motion alert?** Pick an answer to reveal the explanation.

<details>
<summary><strong>A.</strong> The alert stays on until the person leaves.</summary>

That would require the system to keep track of the person. This detector only compares the latest two frames. Try B to see what happens when they match.

</details>

<details>
<summary><strong>B.</strong> The detector stops reporting motion.</summary>

**Correct.** When consecutive frames match, their difference is zero. No region crosses the motion threshold, even though the person is still in view. A person detector could check whether someone is present in a single frame.

[See the motion detection algorithm](https://github.com/rajeshreddy021/Burglar-Alarm-Robot-ROS2-Gazebo#motion-detection-algorithm)

</details>

## Toolbox

| What I work on | What I use |
| --- | --- |
| Data analysis and machine learning | Python, NumPy, pandas, scikit-learn |
| Vision and robotics | OpenCV, ROS 2, Gazebo, Raspberry Pi |
| Web applications | Java, Spring Boot, MySQL, HTML, CSS, JavaScript |
| Programming and development | C, SQL, Git, GitHub, Ubuntu, Windows |

<details>
<summary><strong>What I’m learning</strong></summary>

I’m exploring how retrieval-augmented generation (RAG) helps language models answer questions from documents, and how multimodal models combine text and images.

- **AWS Training &amp; Certification** · Exploring Amazon Nova Models Using Amazon Bedrock · May 2026
- **Scaler Topics** · Spring Boot Course: Certified Course for Essential Skills · June 2026

</details>

<details>
<summary><strong>Beyond the keyboard 🏐</strong></summary>

I played on the team that won our inter-campus volleyball tournament in December 2023. I’ve also served as a class representative and school pupil leader. I speak Telugu, English and Hindi.

</details>

---

I’d love to hear from people working on computer vision, robotics or NLP. [Connect on LinkedIn](https://www.linkedin.com/in/rajesh-reddy-26609731b/) · [View my GitHub activity](https://github.com/rajeshreddy021?tab=overview)
