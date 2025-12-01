## Features

- **Responsive Design**: Adapts to different screen sizes (desktop, tablet, mobile).
- **Accessibility**: Includes skip links, semantic HTML, and proper alt text for images.
- **Clean Layout**: Uses modern CSS for a professional look with a light color scheme and blue accents.
- **Sections**: About, Projects, Skills (with a table), and Contact (with a form).
- **Navigation**: Smooth internal links for easy browsing.

## Technologies Used

- **HTML5**: Semantic structure for better SEO and accessibility.
- **CSS3**: Custom styles for layout, responsiveness, and visual appeal (no frameworks like Bootstrap).
- **No JavaScript**: Pure static site (form submission would need backend integration).

## Getting Started

### Prerequisites
- A web browser (e.g., Chrome, Firefox).
- A text editor (e.g., VS Code) for editing files.
- Optional: A local server for testing (e.g., via VS Code's Live Server extension).

### Installation
1. **Clone or Download**: Download the HTML and CSS files to your local machine.
   - Create a folder for your project (e.g., `portfolio`).
   - Save the HTML as `index.html`.
   - Save the CSS as `styles.css` (or link it externally as described below).

2. **File Structure**:
   ```
   portfolio/
   ├── index.html
   ├── styles.css
   └── profile.jpg  (optional: add your profile image)
   ```

3. **Add External CSS** (if not already done):
   - In `index.html`, inside the `<head>`, add:
     ```html
     <link rel="stylesheet" href="styles.css">
     ```
   - Ensure `styles.css` is in the same directory as `index.html`.

4. **Customize**:
   - Replace placeholders like "Your Name" with your actual details.
   - Update links (e.g., GitHub repos, live demos).
   - Add your profile image (`profile.jpg`) to the `src` in the `<img>` tag.

### Running the Site
- Open `index.html` in your web browser.
- For a better development experience, use a local server to avoid CORS issues with forms or images.

## Usage

- **Navigation**: Use the menu to jump to sections.
- **Projects**: Click links to view demos or source code.
- **Contact Form**: Fill out and submit (note: the form action is a placeholder; integrate with a service like Formspree or Netlify for real submissions).
- **Responsive Testing**: Resize your browser or use developer tools to check mobile views.

## Customization Tips

- **Colors**: Edit the CSS variables or color codes (e.g., change `#007bff` for blue accents).
- **Fonts**: Add Google Fonts by linking them in `<head>` and updating `font-family` in CSS.
- **Add More Sections**: Extend the HTML and CSS as needed.
- **JavaScript**: If you want interactivity (e.g., form validation), add JS files and link them similarly.


3. Submit a pull request.

For questions or feedback, reach out via the contact form in the site!
