# Source Code

This folder contains the source code developed for the Blind Guidance Spectacle System.


import cv2 
from ultralytics import YOLO import speech_recognition as sr import pyttsx3 
import wikipedia import threading import tkinter as tk 
# ================= CONFIG ================= 
ESP32_CAM_URL = "http://192.168.137.77:81/stream" MODEL_PATH = "yolov8n.pt" 
# ================= YOLO INIT ================= model = YOLO(MODEL_PATH) 
# ================= SPEECH INIT ================= 
recognizer = sr.Recognizer() engine = pyttsx3.init() engine.setProperty('rate', 160) speech_lock = threading.Lock() def speak(text): 
with speech_lock: engine.say(text) engine.runAndWait() 
# ================= TKINTER WINDOW ================= 
root = tk.Tk() 
root.title("Voice Assistant Output") root.geometry("500x300") 
text_box = tk.Text(root, wrap=tk.WORD, font=("Arial", 12)) text_box.pack(expand=True, fill=tk.BOTH) 
def update_text(msg): text_box.insert(tk.END, msg + "\n\n") 
text_box.see(tk.END) 
# ================= VOICE ASSISTANT THREAD ================= 
def speech_listener(): 
with sr.Microphone() as source: recognizer.adjust_for_ambient_noise(source) speak("Voice assistant started") update_text("Voice assistant started...") while True: 
try: 
update_text("Listening...") 
audio = recognizer.listen(source, timeout=5, phrase_time_limit=6) query = recognizer.recognize_google(audio) 
update_text(f"You said: {query}") speak("Searching Wikipedia") try: 
summary = wikipedia.summary(query, sentences=2) update_text(f"Wikipedia:\n{summary}") speak(summary) 
except wikipedia.exceptions.DisambiguationError: speak("Your question is unclear") update_text("Ambiguous question") 
except wikipedia.exceptions.PageError: speak("No information found") update_text("No Wikipedia page found") 
except sr.WaitTimeoutError: continue 
except sr.UnknownValueError: speak("Sorry, I could not understand") 
update_text("Could not understand speech") except Exception as e: 
print("Speech error:", e) threading.Thread(target=speech_listener, daemon=True).start() 
# ================= VIDEO STREAM ================= 
cap = cv2.VideoCapture(ESP32_CAM_URL) if not cap.isOpened(): 
print("Cannot open ESP32-CAM stream") exit() 
print("ESP32-CAM stream opened") print("Press ESC to exit") 
# ================= MAIN LOOP ================= 
def video_loop(): 
ret, frame = cap.read() if ret: 
results = model(frame, conf=0.5) detected_labels = set() 
for r in results: 
for box in r.boxes: 
cls = int(box.cls[0]) label = model.names[cls] 
detected_labels.add(label) 
x1, y1, x2, y2 = map(int, box.xyxy[0]) cv2.rectangle(frame, (x1, y1), (x2, y2), (0, 255, 0), 2) cv2.putText( 
frame, label.upper(), (x1, y1 - 10), 
cv2.FONT_HERSHEY_SIMPLEX, 0.7, 
(0, 255, 0), 
2 
) 
# SPEAK ALL OBJECTS (NO DELAY) 
if detected_labels: 
sentence = "Detected " + ", ".join(detected_labels) 
threading.Thread( target=speak, args=(sentence,), daemon=True 
).start() 
cv2.imshow("ESP32-CAM YOLO Detection", frame) if cv2.waitKey(1) & 0xFF == 27: 
cap.release() cv2.destroyAllWindows() root.destroy() 
return 
root.after(10, video_loop) 
# ================= START ================= 
root.after(10, video_loop) root.mainloop()
