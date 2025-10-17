# Ciucaș Landing Page 🍺

Landing page for the Ciucaș promotional campaign - "Win Ciucaș prizes for nature relaxation!"

![Preview](images/preview.png)

## 📋 About the Project

This project is a promotional web page for the Ciucaș campaign held from **May 6 - August 18, 2024**. The page allows users to:

- Enter promotional codes from under the cap
- Claim prizes (beer bottles)
- View the winners of the 600 Ciucaș bicycles
- Find prize redemption centers

## 🎯 Features

- **Responsive design** - optimized for desktop and iPhone 14
- **Registration form** - for promotional codes
- **Winners section** - view list of winners
- **Prize centers** - map with prize pickup locations
- **Form validation** - for all form fields
- **Animations** - interactive and attractive interface

## 🚀 How to Run the Project

### Option 1: Python HTTP Server (Recommended)

```bash
cd /home/vladutaki/Chirpy/ciucas-landing-page
python3 -m http.server 8000
```

Then open in browser: `http://localhost:8000`

### Option 2: Node.js HTTP Server

```bash
npx http-server -p 8000
```

### Option 3: VS Code Live Server

1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

### Option 4: Direct File Opening

You can open the `index.html` file directly in a browser, but some features may not work correctly without a local server.

## 📁 Project Structure

```
ciucas-landing-page/
│
├── index.html              # Main page
├── README.md               # This file
│
├── css/
│   ├── style.css          # Main styles
│   └── style-iphone14.css # Responsive styles for iPhone 14
│
├── js/
│   └── scripts.js         # JavaScript functionality
│
├── fonts/                 # Custom fonts
│
└── images/                # Images and assets
    ├── preview.png        # Page preview
    ├── logo.png
    ├── bere.png
    ├── footer.png
    └── ...
```

## 🛠️ Technologies Used

- **HTML5** - Semantic structure
- **CSS3** - Styling and animations
- **JavaScript** - Interactivity and validation
- **Responsive Design** - Media queries for different devices

## 📱 Main Sections

1. **Header** - Navigation menu with section links
2. **Hero Section** - Main buttons for registration and claim
3. **Instructions** - Step-by-step guide for participation
4. **Registration Form** - For promotional codes
   - Name and surname
   - Date of birth
   - Promotional code (7 alphanumeric characters)
   - Phone number
   - Terms acceptance
5. **Prize Centers** - Locations for prize pickup
6. **Winners** - List of bicycle winners
7. **Footer** - Additional information and products

## 📝 Minimum Requirements

- Modern browser (Chrome, Firefox, Safari, Edge)
- JavaScript enabled
- Internet connection (for external images and fonts)

## 🔧 Development

To modify the project:

1. Edit `index.html` for structure
2. Modify `css/style.css` for general styles
3. Adjust `css/style-iphone14.css` for responsive design
4. Update `js/scripts.js` for functionality
