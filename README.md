# 🖊️ Pen Fight Club

**Flick. Fight. Win.** A nostalgic playground classic remixed into a browser-based tabletop physics game. Pull back, aim, and knock your rivals off the edge to be the last pen standing.

---

## ✨ Features

* **Game Modes:** Play solo against AI opponents or pass-and-play locally with 2 to 4 friends.
* **Pen Workshop:** Customize your loadout by tuning three individual pen components—**Body**, **Grip**, and **Cap/Tip**—across *Attack*, *Balanced*, and *Defense* styles, plus custom color finishes.
* **Three Distinct Arenas:**
  * **The Classroom:** Worn wood with classic friction and balance.
  * **Rooftop at Dusk:** Cool concrete built for fast-paced play.
  * **Neon Arcade:** Slick midnight surfaces for wild slides and spins.
* **Rigid-Body Physics:** Features capsule-based collision detection, angular momentum (spin), surface friction, and dynamic camera zoom.
* **Zero Dependencies:** Built completely with vanilla HTML5, CSS3, and JavaScript Canvas in a single self-contained file[cite: 1].

---

## 🎮 How to Play

1. **Configure Your Match:** Choose *Vs. AI* or *Vs. Friend*, select the number of players (2–4), and pick a base pen preset (*Attacker*, *Balanced*, or *Defensive*).
2. **Customize (Optional):** Click **Modify pen** to enter the exploded-view workshop and fine-tune your pen's stats and color.
3. **Select an Arena:** Pick your preferred tabletop surface.
4. **Take Your Shot:**
   * Click and hold on one of the **3 strike points** along your pen (left end, center, or right end) to control spin and angle.
   * Drag backward to set your power and aim trajectory.
   * Release to flick!
5. **Win the Match:** Knock all opposing pens off the table boundaries while keeping yours on the board[cite: 1].

---

## 🚀 Getting Started

Because the entire game is self-contained in `index.html`, no build tools or local servers are required[cite: 1]:

1. Clone or download the repository.
2. Open `index.html` directly in any modern web browser (Chrome, Firefox, Safari, Edge)[cite: 1].

---

## 🛠️ Tech Stack

* **HTML5 Canvas:** 2.5D perspective projection and 60Hz fixed-timestep physics simulation[cite: 1].
* **CSS3:** Responsive grid layouts, 3D card transforms, and keyframe assembly animations[cite: 1].
* **Vanilla JavaScript:** Custom 2D rigid-body impulse resolution, AI targeting logic, and pointer event handling[cite: 1].
