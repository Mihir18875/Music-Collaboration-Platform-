# Music-Collaboration-Platform-
: The platform will facilitate music collaboration by allowing musicians to work  together on projects, share and edit music files, and maintain their music portfolios.
🎵 Music Player Java Application

A simple Java-based Music Player with a graphical user interface (GUI) built using Swing. Users can log in, select songs in WAV format, play/pause music, adjust volume, and share songs with others.

🛠 Features
Login Page: Simple username login before accessing the player.

Song Selection: Browse and select WAV files from your local system.

Play/Pause: Play or pause the selected song.

Volume Control: Adjust volume using a slider.

Song Sharing: Add songs to a shared list for others to view.

Song List: View the list of shared songs in the application. 

📂 Supported File Formats
Only WAV files are supported for playback due to the limitations of javax.sound.sampled.Clip.

🛠 Technologies Used
Java
Swing GUI Toolkit
Java Sound API (javax.sound.sampled)

📌 How It Works
Login Page: User enters a username and clicks "Login".

Home Page:
Click "Select Song" to choose a WAV file.

Click "Play" to start playing the song.

Use "Pause" to stop playback temporarily.

Adjust the volume using the slider.

Click "Share" to add the song to the shared song list.

⚡ Notes

The application only supports WAV audio files.

Volume adjustment works only while a song is playing.

The shared song list only persists during the runtime of the application (no database or file storage implemented).
