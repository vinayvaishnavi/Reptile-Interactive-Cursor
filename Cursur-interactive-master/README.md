🦎 Reptile Interactive Cursor

This project creates a **reptile-like creature** that follows your mouse cursor using HTML5 Canvas and JavaScript.  
It simulates a lizard with a body, legs, and tail that move dynamically in real time.

✨ Features
- Procedural reptile simulation built with **canvas drawing + segment system**.
- The reptile **follows your mouse** smoothly across the screen.
- Randomized body proportions (legs, tail) for variation.
- Shorter, cleaner reptile (neck, torso, and tail optimized).
- Works directly in the browser, no extra libraries required.

📂 Project Structure

reptile-cursor/
│── index.html      # Main HTML page
│── script.js       # Reptile logic and animation
│── README.md       # Project documentation

🚀 How to Run
1. Clone or download this repository.
2. Open the project folder in **VS Code** (or any editor).
3. Open `index.html` in your browser, or use the **Live Server** VS Code extension.
4. Move your mouse around and watch the reptile follow your cursor!

🎮 Controls
- **Mouse move** → The reptile follows your cursor.
- **Mouse click** → The creature reacts (can be extended with more effects).
- **Randomizer** → Each reload spawns a reptile with a slightly different size/leg/tail configuration.

⚙️ Customization
If you want to tweak the reptile:
- **Neck length** → change the neck loop count inside `setupLizard`.
- **Torso length** → change the torso loop count inside `setupLizard`.
- **Tail length** → adjust the randomizer at the bottom of `script.js`.

Example (shorter reptile tail):
js
Math.floor(2 + Math.random() * legNum * 3);

🛠️ Tech Stack

* **HTML5 Canvas**
* **JavaScript (ES6)**
* **CSS (for canvas styling only)**

📷 Preview


Here’s what the reptile looks like:






<img width="478" height="478" alt="Screenshot (561)" src="https://github.com/user-attachments/assets/7baf53cb-563e-43d7-bfd2-18b68fc4f797" />

📜 License

This project is open-source.
Feel free to modify and use for personal or educational projects.
