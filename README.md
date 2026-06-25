# Task 3: Temperature Converter

A responsive and visually stunning web-based **Temperature Converter** built using HTML, CSS (with premium design styling), and vanilla JavaScript. This tool allows users to seamlessly convert temperatures between **Celsius**, **Fahrenheit**, and **Kelvin** with real-time feedback.

---

##  Objective
The primary objective of this project is to develop a user-friendly, responsive temperature conversion application that:
- Accepts a temperature input from the user.
- Allows the user to select the input unit (Celsius, Fahrenheit, or Kelvin).
- Calculates and displays the converted values in all three units simultaneously.
- Offers an immersive visual experience with a modern, dynamic glassmorphic card interface, an animated gradient background, and active card glow effects corresponding to the entered temperature.

---

##  Tools & Technologies Used
- **HTML5**: Structured the application elements (inputs, select dropdowns, buttons, and result container).
- **CSS3 (Vanilla)**: 
  - Styled with a **glassmorphic design** using `backdrop-filter: blur()`, semi-transparent borders, and shadows.
  - Implemented a dynamic, moving gradient background using CSS `@keyframes`.
  - Added responsiveness using media queries for smaller viewports.
- **JavaScript (ES6)**: 
  - Managed the conversion logic using standard thermodynamic formulae.
  - Handled input validation (e.g., checking for invalid/empty inputs).
  - Dynamically manipulated the DOM to display outputs and update the card's outer glow color based on the input temperature range (cold: blue, temperate: green, hot: red).

---

##  Steps Performed
1. **Structuring the App (`index.html`)**:
   - Created a clean container holding a glassmorphic card component.
   - Included input fields for temperature entry, dropdown unit selection, a conversion action button, and a box for displaying output.

2. **Styling and Animations (`style.css`)**:
   - Integrated Google Fonts (`Poppins`) for clean typography.
   - Designed a full-screen, rotating multi-color linear gradient background.
   - Modeled the main converter card with glassmorphic properties (semi-transparent white backdrop, thin translucent borders, and smooth transitions).
   - Designed hover effects and responsiveness.

3. **Developing Conversion Logic (`index.html` inline `<script>`)**:
   - Read and parsed user input as a float.
   - Executed conversion calculations depending on the selected input unit:
     - **Celsius input**: $F = (C \times \frac{9}{5}) + 32$, $K = C + 273.15$
     - **Fahrenheit input**: $C = (F - 32) \times \frac{5}{9}$, $K = C + 273.15$
     - **Kelvin input**: $C = K - 273.15$, $F = (C \times \frac{9}{5}) + 32$
   - Formatted output values to two decimal places for precision.
   - Added conditional logic to dynamically change the card's shadow glow color:
     - **Blue glow** for cold temperatures ($\le 0$)
     - **Green glow** for temperate temperatures ($0 < \text{temp} \le 30$)
     - **Red glow** for hot temperatures ($> 30$)

---

##  Outcome
The completed application successfully provides a fluid and visually satisfying conversion tool:
- **Instant Conversions**: Instantly provides converted temperatures across Celsius, Fahrenheit, and Kelvin units.
- **Dynamic Visual Cues**: The UI feels alive and responds to user inputs through color-coded status glows (hot/temperate/cold).
- **High Responsiveness**: Works seamlessly across desktop and mobile browsers.

## liveDemo : https://thiru-glitch-cmd.github.io/-OIBSIP_WebDevelopment-_Task-3/
