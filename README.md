📸 Smart Attendance Management System
📌 Overview

The Smart Attendance Management System is a face recognition-based application that automates student attendance. It eliminates manual attendance marking by identifying individuals using computer vision and storing attendance records in a database.

🚀 Features
👤 Face Detection & Recognition
🧑‍🎓 Student Registration Module
🕒 Automatic Attendance Marking
📊 Real-Time Attendance Tracking
🗂️ Database Integration
🔔 Attendance Notifications (if implemented)
🛠️ Tech Stack

Programming Language: Python
Libraries: OpenCV, NumPy, Face Recognition
Database: MySQL / SQLite (update as per your project)
Framework (if used): Flask / Django
Tools: Git, GitHub


📂 Project Structure
Smart-Attendance-System/
│── dataset/                # Stored face images
│── models/                 # Trained models
│── attendance/             # Attendance records
│── app.py                  # Main application file
│── database.py             # DB connection
│── requirements.txt        # Dependencies
│── README.md


⚙️ Installation & Setup
Clone the repository:
git clone https://github.com/your-username/smart-attendance-system.git
cd smart-attendance-system
Install dependencies:
pip install -r requirements.txt
Run the application:
python app.py


🧠 How It Works
Capture face images and store them in the dataset
Train the model using stored images
Detect and recognize faces using webcam
Mark attendance automatically in the database


📊 Future Improvements
Mobile app integration
Cloud database support
Anti-spoofing (prevent fake faces)
Dashboard analytics


⚠️ Limitations
Accuracy depends on lighting conditions
Requires proper dataset for better recognition
Real-time performance may vary based on hardware
🤝 Contributing

Contributions are welcome! Feel free to fork the repo and submit pull requests.

📄 License
This project is for educational purposes.


👨‍💻 Author
Vishal Desai
Sarika Khot
