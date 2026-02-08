🎵 Advanced Media Player (Circular Doubly Linked List Based)
📌 Project Overview

This project is a responsive web-based media player that supports both MP3 audio and MP4 video playback. The player is built using HTML, CSS, and JavaScript and implements an advanced Circular Doubly Linked List data structure to efficiently manage and navigate the playlist.

Unlike traditional array-based playlist management, this project demonstrates how linked list concepts can be applied in real-world UI applications.

🚀 Features
🎧 Media Playback

Supports MP3 Audio Files

Supports MP4 Video Files

Automatic switching between audio and video players

Auto-play next song when current media ends

Circular playback (playlist loops automatically)

📂 Playlist Management

Upload multiple media files from local system

Dynamic playlist creation

Delete songs from playlist

Rearrange songs (Move Up / Move Down)

Select any song to play instantly

Playlist renaming feature

🔄 Circular Doubly Linked List Implementation

Each media file is stored as a node

Nodes contain:

Media name

Media file URL

Next pointer

Previous pointer

Enables:

Efficient forward navigation

Efficient backward navigation

Infinite playlist looping

Dynamic deletion without restructuring

🖥 UI Features

Dark themed modern interface

Responsive design (Desktop, Tablet, Mobile supported)

Queue highlighting for currently playing media

Rotating playlist order display

Playback indicator for active media

🧠 Data Structures Used
Circular Doubly Linked List

Used for playlist management to allow:

Bidirectional traversal

Continuous looping playback

Efficient node insertion and deletion

Dynamic reordering of playlist

📱 Responsive Design

The interface adapts to different screen sizes using:

Flexbox Layout

Media Queries

Mobile-friendly controls

🛠 Technologies Used

HTML5

CSS3 (Flexbox + Responsive Design)

JavaScript (ES6)

HTML Media API

DOM Manipulation

⚙ How It Works

User uploads MP3 or MP4 files.

Files are converted into temporary playable URLs.

Each file is inserted into a circular doubly linked list.

The media player loads files dynamically.

Playlist order updates based on current playback position.

🎯 Learning Outcomes

This project demonstrates:

Practical implementation of linked lists in UI applications

Media handling using JavaScript

Dynamic DOM rendering

Responsive web design principles

Event-driven programming

💡 Future Improvements (Optional)

Shuffle mode

Repeat modes

Drag and drop playlist reordering

Playlist saving using local storage

Audio visualizer

Multiple playlist support

👨‍💻 Author

Kushal Batra

BS Programming & Data Science – IIT Madras
