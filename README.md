# 📦 Amazon Clone - Static Responsive Web UI

A visually stunning, high-fidelity replica of the Amazon India (`Amazon.in`) homepage landing page, crafted using semantic HTML5 and vanilla CSS3. This project showcases structured layouts, navigation grids, absolute positioning, hover effects, and CSS styling techniques to deliver a realistic replica of the Amazon user experience.

---

## 🎨 Live Preview & Screenshot

Here is a preview of the landing page:

*Tip: You can add a screenshot of your website here! Add your image to the repository and link it below:*
```markdown
![Amazon Clone Preview](./images/preview-screenshot.png)
```

---

## ✨ Features

- **🛒 Authentic Amazon Navigation Header**:
  - **Amazon.in Branding**: Domain-specific styling for the Indian marketplace.
  - **Location Selector**: Styled "Deliver to piyush | Gwalior" panel with custom icons.
  - **Categorized Search Bar**: An input field paired with a dropdown listing 40+ departments (Electronics, Prime Video, Books, Fashion, etc.) and a custom search icon button.
  - **Language Toggle**: Multilingual dropdown supporting English (EN) and Hindi (HI).
  - **Account & Orders Section**: Dedicated selectors for "Account & Lists" and "Returns & Orders".
  - **Shopping Cart**: Styled cart badge for quick navigation.
- **🤖 Rufus (AI Shopping Assistant) Panel**: Integration banner highlighting Amazon's AI shopping assistant, complete with custom SVG vector graphics.
- **⚡ Sub-header Navigation Links**: Fully styled navigation list containing links to Prime Day Deals, Fresh, MX Player, Sell, Buy Again, Gift Cards, and Amazon Pay.
- **🎬 Interactive Hero Carousel**: Slideshow container holding promotional banner backdrops (`back1.jpg`, `back2.jpg`, etc.) with responsive overlays.
- **🏷️ Product & Deals Grid**: A multi-column flexbox grid showcasing actual deals:
  - **Discount Badges**: Styled labels (e.g., "35% off", "83% off") utilizing custom background colors (`#CC0C39`).
  - **Prime Exclusives**: Distinctive "Prime Day Deal" and "With Prime" badges.
  - **Multi-Category Content**: Curated blocks for styling tools (hair dryers, straighteners), recent history recommendations, clothing, 4+ star deals, and upcoming launches.

---

## 🛠️ Built With

- **HTML5**: Semantic markup including `<nav>`, `<main>`, `<ul>`, `<li>`, `select`, and standard form input tags.
- **CSS3**: Vanilla CSS styling, flexbox layouts, absolute positioning overlays, custom border adjustments, box-shadows, and text anti-aliasing techniques.
- **SVGs**: High-quality inline vector graphic for Rufus assistant branding.

---

## 🚀 Local Setup

To run the Amazon Clone on your local machine:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```
2. **Navigate into the project directory**:
   ```bash
   cd "project 2 amazon clone"
   ```
3. **Open the page**:
   - Double-click the `index.html` file to open it in your web browser.
   - *Or* right-click `index.html` in VS Code and select **Open with Live Server** to enable live-reload.

---

## 🌐 Deploying to Render (Step-by-Step Guide)

Render allows you to host static websites for free. Here is how to publish your Amazon Clone:

### Step 1: Push Your Code to GitHub
Ensure all your files, including `index.html`, `style.css`, and the `images` folder, are committed and pushed to a repository on your GitHub account.

### Step 2: Sign In to Render
Go to [dashboard.render.com](https://dashboard.render.com) and log in using your **GitHub account**.

### Step 3: Create a New Static Site
1. Click the blue **New** button in the top right corner.
2. Select **Static Site** from the dropdown menu.

### Step 4: Link Your GitHub Repository
1. Select your Amazon Clone repository from the list and click **Connect**.
2. *Note: If the repository isn't visible, click the link to configure GitHub permissions on Render and allow access.*

### Step 5: Configure Build Settings
On the settings screen, configure the following values:
- **Name**: `amazon-clone` (or any URL name you prefer)
- **Branch**: `main` (or whichever branch holds your production code)
- **Build Command**: *(Leave this field completely empty)*
- **Publish Directory**: `.` (A single dot, meaning the root directory containing your `index.html`)

### Step 6: Deploy!
1. Click the **Create Static Site** button at the bottom of the page.
2. Render will download your code and host the site.
3. Once the build status turns green, click the URL at the top left of the dashboard (e.g., `https://amazon-clone-xxxx.onrender.com`) to view your live website!

---

## 📝 License

Distributed under the MIT License. See [LICENSE](https://opensource.org/licenses/MIT) for more information.
