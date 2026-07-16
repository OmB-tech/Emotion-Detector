# AWS Rekognition - Human Emotion Analytics Dashboard

A premium, serverless web application that utilizes AWS Rekognition to detect, analyze, and log human emotions in real time. The project features an ultra-modern glassmorphic console dashboard designed with custom CSS variables, smooth staggered entrance animations, and a high-tech cinematic scanner overlay.

---

## 📸 Interface Preview

### Home Dashboard Viewport
![Home Dashboard Viewport](assets/home.png)

### Real-Time Detection Logs & Spotlight
![Detection History Logs](assets/history.png)

---

## 🛠️ Serverless Architecture & Stack

This application is built on top of a fully serverless backend architecture running on Amazon Web Services (AWS):

- **Frontend (Single Page Application)**: High-performance vanilla HTML5, CSS3, and JavaScript, leveraging CSS custom variables, keyframe animations, and custom notification systems.
- **AWS API Gateway**: Exposes the REST endpoints and routes incoming traffic to appropriate microservices.
- **AWS Lambda**: Executes serverless logic for detecting emotions, retrieving database records, and spotlighting the happiest user.
- **Amazon S3**: Stores base64 captured snapshots securely.
- **Amazon Rekognition**: AWS computer vision engine used to run facial analysis and return emotion tags along with confidence score percentages.
- **Amazon DynamoDB**: Key-value NoSQL database storing observer names, dominant emotion tags, confidence metrics, and S3 image URLs.

---

## 🚀 Key Features

1. **Cinematic Scanner Viewport**: Active camera feed with decorative corner brackets, connection badges, and a glowing neon laser-scanning sweep line animation.
2. **Control Deck Console**: Responsive user interface for entering subject names, capturing camera snapshots, retaking photos, and initiating analyses.
3. **Dynamic Result Feed**:
   - Spotlights the dominant emotion with corresponding animated emojis.
   - Shows confidence score gauges rendered as animated glowing progress bars with moving sweep lines.
   - Displays the analyzed target snapshot side-by-side.
4. **Spotlight Banner**: Highlights the **"Happiest Person"** detected across all sessions dynamically.
5. **Real-Time Log History**: Fetches log records from DynamoDB and displays them in a modern, responsive table view.
6. **Built-in Confetti System**: Triggers fullscreen canvas particle animations whenever a `HAPPY` emotion is successfully detected.

---

## 📂 AWS Component Snapshots

Below are the snapshots illustrating the backend pipeline configuration:

| AWS Lambda Functions | Amazon S3 Buckets | Amazon DynamoDB Tables |
|:---:|:---:|:---:|
| ![AWS Lambda Functions](assets/lambda.png) | ![Amazon S3 Bucket](assets/bucket.png) | ![DynamoDB Table](assets/dynamo.png) |

---

## 📖 How to Run Locally

Since the frontend is built entirely using standard HTML/CSS/JS, you can launch it instantly:

1. **Directly**: Double-click `index.html` to open it in any web browser.
2. **VS Code Live Server**: Right-click `index.html` and click **"Open with Live Server"**.
3. **Local Terminal**:
   ```bash
   # On Windows:
   start index.html
   ```

## 🎮 How to Use

1. Enter your name in the **Observer / Subject Name** field in the Control Deck.
2. Click **Start Session** to initialize your webcam (approve permission requests if prompted).
3. Align your face inside the cinematic corner brackets and click **Capture Snapshot**.
4. Review the frozen preview. Click **Retake** to capture a new photo, or **Analyze** to submit.
5. Watch the scanner overlay scan your face, and view the confidence progress rings and historical logs update instantly.
