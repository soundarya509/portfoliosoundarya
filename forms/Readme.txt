# 🌐 Burra Soundarya — Personal Portfolio Website

A fully responsive personal portfolio website built with **HTML, CSS, JavaScript, and Bootstrap 5**.  
It showcases my skills, projects, experience, and contact information as a Full Stack Developer.

---

## 👩‍💻 About Me

**Burra Soundarya**  
Full Stack Developer | Java | Spring Boot | React.js | Machine Learning Enthusiast  
📍 Hyderabad, Telangana, India  
📧 soundaryaburra911@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/soundarya-goud-515572297/)  
🐙 [GitHub](https://github.com/soundarya509)

---

## 🚀 Live Demo

> Deploy this project using **GitHub Pages**, **Netlify**, or **Vercel**.  
> Once deployed, update this link:  
> 🌍 `https://soundarya509.github.io/portfolio`

---

## 📁 Project Structure

```
portfolio/
│
├── index.html                  # Main single-page website
├── portfolio-details.html      # Dynamic project details page
│
├── assets/
│   ├── css/
│   │   └── main.css            # All custom styles
│   ├── js/
│   │   └── main.js             # Bootstrap template JS (AOS, Isotope, Typed, Swiper)
│   └── img/
│       ├── myprofilebg.jpg     # Profile photo
│       └── portfolio/          # Project screenshots
│           ├── calculator.jpg
│           ├── mask.png
│           ├── withoutmask.jpg
│           ├── jobportal1.png
│           ├── Medical_Image_Segmentation_Pneumothorax_Cover_A4.png
│           ├── e-commerce.jpg
│           ├── product-2.jpg
│           ├── task_management_image.jpg
│           └── weather_app_cover (1).jpg
│
└── assets/vendor/              # Third-party libraries (Bootstrap, AOS, Swiper, etc.)
```

---

## 🛠️ Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Structure   | HTML5                               |
| Styling     | CSS3, Bootstrap 5                   |
| Scripting   | JavaScript (ES6+)                   |
| Animations  | AOS (Animate on Scroll)             |
| Slider      | Swiper.js                           |
| Lightbox    | GLightbox                           |
| Filtering   | Isotope Layout                      |
| Typing FX   | Typed.js                            |
| Counters    | PureCounter                         |
| Fonts       | Google Fonts (Raleway, Poppins, Roboto) |
| Icons       | Bootstrap Icons                     |
| Contact Form| Web3Forms API                       |
| Template    | iPortfolio — BootstrapMade          |

---

## 📌 Sections

| Section    | Description                                               |
|------------|-----------------------------------------------------------|
| Hero       | Animated typing intro with name and role                  |
| About      | Personal info, education, skills summary                  |
| Stats      | Counters for projects, internships, certifications, hours |
| Skills     | Animated progress bars for technical skills               |
| Resume     | Education, experience, certifications timeline            |
| Portfolio  | 3×3 filterable project grid with cards                    |
| Contact    | Contact form (Web3Forms) + location, email, social links  |

---

## 💼 Featured Projects

| # | Project | Category | Tech |
|---|---------|----------|------|
| 1 | Responsive Calculator | Web App | HTML, CSS, JavaScript |
| 2 | Face Mask Detection | ML Project | Python, TensorFlow, OpenCV |
| 3 | Job Portal UI | React App | React.js, Axios, REST API |
| 4 | Medical Image Segmentation | ML Project | Python, U-Net, PyTorch |
| 5 | E-commerce Platform | Full Stack | React.js, Spring Boot, MySQL |
| 6 | Music Player App | Web App | HTML, CSS, Web Audio API |
| 7 | Task Management App | React App | React.js, Redux |
| 8 | Blog Platform | Full Stack | Spring Boot, Thymeleaf, MySQL |
| 9 | Weather App | Web App | JavaScript, OpenWeatherMap API |

> Each project card links to `portfolio-details.html?project=<key>` which dynamically renders the correct project info, tech stack, features, and a GitHub button.

---

## ⚙️ How to Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/soundarya509/portfolio.git

# 2. Navigate into the project folder
cd portfolio

# 3. Open in browser
# Simply open index.html in any browser
# OR use Live Server in VS Code for best results
```

> **Note:** No build tools, Node.js, or npm required. This is a pure static site.

---

## 🚢 Deployment

### GitHub Pages
```bash
# 1. Push your code to a GitHub repository named:
#    soundarya509.github.io  OR  any repo + enable Pages

# 2. Go to Settings → Pages
# 3. Source: Deploy from branch → main → / (root)
# 4. Your site will be live at:
#    https://soundarya509.github.io/portfolio
```

### Netlify (Drag & Drop)
1. Go to [netlify.com](https://netlify.com)
2. Drag and drop the entire project folder
3. Your site is live instantly with a free URL

---

## ✏️ Customization Guide

### Update Personal Info
Edit `index.html`:
- **Name** → search `Burra Soundarya` and replace
- **Email** → search `soundaryaburra911@gmail.com`
- **Phone** → search `+91 7075660479`
- **LinkedIn / GitHub** → update `href` in the social links

### Update Profile Photo
Replace:
```
assets/img/myprofilebg.jpg
```

### Add a New Project
**Step 1** — Add a new card in the portfolio grid inside `index.html`:
```html
<div class="portfolio-item isotope-item filter-web">
  <div class="port-card">
    <div class="card-img">
      <span class="card-cat">Web App</span>
      <img src="./assets/img/portfolio/your-image.jpg" alt="Your Project">
      <div class="card-overlay">
        <a href="./assets/img/portfolio/your-image.jpg" class="glightbox">
          <i class="bi bi-eye"></i>
        </a>
        <a href="portfolio-details.html?project=yourkey">
          <i class="bi bi-arrow-up-right"></i>
        </a>
      </div>
    </div>
    <div class="card-body">
      <p class="card-title">Your Project Name</p>
      <p class="card-sub">Short description</p>
      <div class="card-tags"><span>Tech1</span><span>Tech2</span></div>
      <div class="card-footer-row">
        <a href="portfolio-details.html?project=yourkey" class="details-btn">
          View Details <i class="bi bi-arrow-right"></i>
        </a>
        <a href="https://github.com/soundarya509" class="github-icon-link">
          <i class="bi bi-github"></i>
        </a>
      </div>
    </div>
  </div>
</div>
```

**Step 2** — Add its data object in `portfolio-details.html` inside the `projects` object:
```javascript
yourkey: {
  title:       "Your Project Name",
  category:    "Web App",
  status:      "Completed",
  tech:        ["HTML5", "CSS3", "JavaScript"],
  github:      "https://github.com/soundarya509",
  slides:      [{ src: "./assets/img/portfolio/your-image.jpg", alt: "Alt text" }],
  description: "A brief description of your project.",
  features:    ["Feature one", "Feature two", "Feature three"]
}
```

### Update Contact Form
The form uses [Web3Forms](https://web3forms.com). To change the recipient email:
1. Go to web3forms.com and create a free account
2. Generate your access key
3. Replace the value in `index.html`:
```html
<input type="hidden" name="access_key" value="YOUR_NEW_KEY_HERE">
```

---

## 📞 Contact

| Channel  | Details |
|----------|---------|
| Email    | soundaryaburra911@gmail.com |
| Phone    | +91 7075660479 |
| LinkedIn | [soundarya-goud-515572297](https://www.linkedin.com/in/soundarya-goud-515572297/) |
| GitHub   | [soundarya509](https://github.com/soundarya509) |

---

## 📄 License

This project is based on the **iPortfolio** template by [BootstrapMade](https://bootstrapmade.com/).  
Template License: [BootstrapMade License](https://bootstrapmade.com/license/)  
Personal content & customizations © 2024 **Burra Soundarya**. All rights reserved.

---

<p align="center">Made with ❤️ by <strong>Burra Soundarya</strong></p>