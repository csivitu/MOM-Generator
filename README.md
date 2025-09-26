# 📝 MOM Generator App

The **MOM Generator App** automatically generates **Minutes of Meeting (MoM)** from audio or video files uploaded by the user. The backend processes the file by:

1. Transcribing the content using a local instance of **Whisper**.
2. Sending the transcription to **Gemini LLM** via API to generate the MoM.
3. Returning the generated MoM to the frontend, where it is displayed in the app.

---

## ⚙️ Requirements to Run the Project

### 🔧 Backend Setup

1. Open a terminal in the `backend` folder and create a virtual environment:
```bash
   python -m venv venv
   ```
Activate the virtual environment:

```bash
.\venv\Scripts\activate
Install dependencies:
```
bash
```
pip install -r requirements.txt
Run the backend server:
```
bash
```
flask --app main run --host=0.0.0.0
```

# 🔑 API Key Setup
Generate your own API key from Google AI Studio.

Save the key in a file named apiKey.txt inside the backend folder.

# 📦 FFmpeg Requirement
Download the FFmpeg binary from the official site.

Add the path to its bin folder to your system’s PATH environment variable.

# 📱 Flutter Setup
Follow the official Flutter installation guide to set up Flutter on your system.

In the file OverlayWidgets.dart, update the IP address in the generateTranscription() function to match your local backend IP.

⚠️ Note: Do not modify backend files. All development and issue tracking should be focused on the frontend.




