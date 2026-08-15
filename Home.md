<html>
<body>
<!--StartFragment--><html><head></head><body><p>Welcome to the <strong>Portfolio</strong> project wiki.</p><p>This repository contains a lightweight, responsive developer portfolio built with <strong>plain HTML, CSS, and JavaScript</strong>. It presents backend-development work, technical skills, selected projects, experience, contact information, and a bilingual English/Farsi interface.</p><p>The project intentionally avoids frameworks and build systems, making it easy to run, modify, and deploy as a static website.</p><hr><h2>Project Overview</h2><p>The portfolio is designed around a backend-developer profile with a focus on <strong>Django</strong> and <strong>Laravel</strong>.</p><p>The website contains several major sections:</p><ul><li><p>About</p></li><li><p>Skills &amp; Tools</p></li><li><p>Selected Projects</p></li><li><p>Experience</p></li><li><p>Contact</p></li><li><p>Resume</p></li><li><p>GitHub and external links</p></li></ul><p>The interface supports both <strong>English and Persian (Farsi)</strong> and automatically switches the document direction between <code inline="">ltr</code> and <code inline="">rtl</code>.</p><hr><h2>Technology Stack</h2>
Area | Technology
-- | --
Structure | HTML5
Styling | CSS3
Client-side logic | JavaScript
Backend focus | Django, Laravel
Additional frameworks | Flask, FastAPI
Databases | PostgreSQL, MySQL, MongoDB, SQLite
Caching / infrastructure | Redis
Containers | Docker
CI/CD | GitHub Actions, GitLab CI
Cloud / networking | GCP, Cloudflare
Contact system | EmailJS
Internationalization | Custom JavaScript i18n
Deployment | GitHub Pages / Netlify / Vercel / Cloudflare Pages

<hr><h2>Architecture</h2><p>The project is a static frontend application.</p><pre><code class="language-mermaid">graph TD
    A[index.html] --&gt; B[style.css]
    A --&gt; C[i18n.js]
    A --&gt; D[main.js]

    C --&gt; E[English translations]
    C --&gt; F[Farsi translations]

    D --&gt; G[Theme System]
    D --&gt; H[Language System]
    D --&gt; I[Scroll Progress]
    D --&gt; J[Scroll Reveal]
    D --&gt; K[Contact Form]

    K --&gt; L[EmailJS]

    A --&gt; M[assets]
    M --&gt; N[Project Screenshots]
    M --&gt; O[Hero Image]
    M --&gt; P[Resume]
</code></pre><p>The main HTML document provides the page structure, <code inline="">style.css</code> controls the visual system, <code inline="">i18n.js</code> contains translations, and <code inline="">main.js</code> handles interactive behavior.</p><hr><h2>Project Structure</h2><pre><code class="language-text">.
├── assets/
│   ├── projects/
│   │   ├── live-talk.webp
│   │   └── mini-digi.webp
│   ├── apple-touch-icon.webp
│   ├── favicon-32.webp
│   ├── favicon-64.webp
│   ├── hero.webp
│   ├── mini-digi.mp4
│   └── resume.pdf
│
├── .github/
│   └── workflows/
│
├── CNAME
├── Dockerfile
├── flowchart.txt
├── i18n.js
├── index.html
├── LICENSE
├── main.js
├── README.md
├── sitemap.xml
└── style.css
</code></pre><hr><h2>User Interface</h2><h3>Navigation</h3><p>The navigation provides direct access to:</p><ul><li><p>About</p></li><li><p>Skills</p></li><li><p>Projects</p></li><li><p>Experience</p></li><li><p>Contact</p></li></ul><p>It also contains controls for changing the language and visual theme.</p><h3>Hero</h3><p>The hero section introduces the developer and highlights:</p><ul><li><p>Availability for work</p></li><li><p>Backend-development specialization</p></li><li><p>Django and Laravel</p></li><li><p>Coding experience</p></li><li><p>Number of shipped projects</p></li><li><p>Core technology stacks</p></li></ul><p>The main calls to action lead visitors to the projects and contact sections.</p><hr><h2>Internationalization</h2><p>The portfolio has a custom bilingual system implemented in <code inline="">i18n.js</code>.</p><p>Supported languages:</p><ul><li><p>English</p></li><li><p>Farsi</p></li></ul><p>Elements containing a <code inline="">data-i18n</code> attribute are replaced using the corresponding translation key.</p><p>For example:</p><pre><code class="language-html">&lt;span data-i18n="nav_projects"&gt;Projects&lt;/span&gt;
</code></pre><p>The JavaScript translation system changes the text dynamically.</p><p>For Farsi, the document direction is also changed:</p><pre><code class="language-javascript">document.documentElement.dir = lang === "fa" ? "rtl" : "ltr";
</code></pre><p>The selected language is persisted in <code inline="">localStorage</code>, so the visitor's preference remains after refreshing the page.</p><hr><h2>Theme System</h2><p>The portfolio supports:</p><ul><li><p>Dark mode</p></li><li><p>Light mode</p></li></ul><p>The theme is controlled through the <code inline="">data-theme</code> attribute on the root HTML element.</p><pre><code class="language-html">&lt;html data-theme="dark"&gt;
</code></pre><p>JavaScript switches between the two themes and stores the selected theme in <code inline="">localStorage</code>.</p><p>This allows the visitor to return to the site without losing their preferred theme.</p><hr><h2>Scroll Effects</h2><p>The frontend includes two scroll-based features.</p><h3>Scroll Progress</h3><p>A fixed progress indicator tracks how far the visitor has travelled through the page.</p><p>The percentage is calculated from the document's scroll position and applied to the progress element.</p><h3>Scroll Reveal</h3><p>Sections using the <code inline="">.reveal</code> class are observed with <code inline="">IntersectionObserver</code>.</p><p>When a section enters the viewport, JavaScript adds the <code inline="">visible</code> class.</p><p>This provides animated section entrances without requiring an animation framework.</p><p>The implementation also respects the browser's reduced-motion preference through the project's CSS.</p><hr><h2>Projects</h2><h3>mini-digi</h3><p><strong>mini-digi</strong> is a Django e-commerce platform.</p><p>The portfolio highlights several aspects of the project:</p><ul><li><p>Django</p></li><li><p>E-commerce functionality</p></li><li><p>Dark/light theme</p></li><li><p>EN/FR/RU internationalization</p></li><li><p>AJAX dashboard search</p></li><li><p>Custom global rate-limiting middleware</p></li></ul><p>The project is linked directly from the portfolio's Projects section.</p><h3>Live-Talk</h3><p><strong>Live-Talk</strong> is a Django-based web platform focused on live:</p><ul><li><p>Speech-to-text</p></li><li><p>Text-to-speech</p></li></ul><p>The portfolio presents it as a live web tool project.</p><hr><h2>Contact System</h2><p>The contact section contains a client-side form with:</p><ul><li><p>Name</p></li><li><p>Email</p></li><li><p>Project type</p></li><li><p>Message</p></li></ul><p>The form uses <strong>EmailJS</strong> to send submissions.</p><p>The submission flow is:</p><pre><code class="language-mermaid">sequenceDiagram
    participant U as Visitor
    participant F as Portfolio Form
    participant J as main.js
    participant E as EmailJS
    participant M as Email Inbox

    U-&gt;&gt;F: Fill contact form
    U-&gt;&gt;F: Submit
    F-&gt;&gt;J: Prevent normal form submission
    J-&gt;&gt;E: Send form data
    E-&gt;&gt;M: Deliver email
    E--&gt;&gt;J: Response
    J--&gt;&gt;F: Show success/error message
</code></pre><p>The JavaScript disables the submit button while the request is being processed and displays a localized success or error message.</p><hr><h2>Configuration</h2><p>EmailJS configuration is required for the contact form.</p><p>The project uses three values:</p><pre><code class="language-javascript">const EMAILJS_PUBLIC_KEY = "...";
const EMAILJS_SERVICE_ID = "...";
const EMAILJS_TEMPLATE_ID = "...";
</code></pre><p>Only the EmailJS <strong>public key</strong> should be exposed in frontend code.</p><p>Private or secret credentials must never be placed in the public repository.</p><p>For a production application requiring stronger protection, contact processing can instead be moved to a server-side API.</p><hr><h2>Responsive Design</h2><p>The portfolio is designed to work across desktop and mobile screen sizes.</p><p>The layout collapses into a single-column structure on smaller screens, with the main responsive breakpoint documented around <strong>860px</strong>.</p><p>The site does not depend on a CSS framework.</p><hr><h2>Deployment</h2><p>Because the project has no build process or package dependency requirement, it can be deployed as a static website.</p><p>Supported deployment approaches include:</p><ul><li><p>GitHub Pages</p></li><li><p>Netlify</p></li><li><p>Vercel</p></li><li><p>Cloudflare Pages</p></li><li><p>Any conventional static web server</p></li></ul><p>For GitHub Pages, the repository can be deployed directly from the <code inline="">main</code> branch.</p><p>The repository also contains a <code inline="">CNAME</code> file for custom-domain configuration.</p><hr><h2>Local Development</h2><p>No package manager or build tool is required.</p><p>The simplest option is to open:</p><pre><code class="language-text">index.html
</code></pre><p>directly in a browser.</p><p>Alternatively, run a local HTTP server:</p><pre><code class="language-bash">python3 -m http.server 8000
</code></pre><p>Then open:</p><pre><code class="language-text">http://localhost:8000
</code></pre><p>Using a local HTTP server is recommended when testing browser behavior that depends on HTTP rather than the <code inline="">file://</code> protocol.</p><hr><h2>Important Files</h2><h3><code inline="">index.html</code></h3><p>Contains the complete page structure and content.</p><p>Major sections include:</p><pre><code class="language-text">Navigation
Hero
About
Skills
Projects
Experience
Contact
Footer
</code></pre><h3><code inline="">style.css</code></h3><p>Contains the visual design system, responsive layouts, cards, buttons, typography, themes, animations, and mobile behavior.</p><h3><code inline="">main.js</code></h3><p>Contains the primary interactive behavior:</p><ul><li><p>Scroll progress</p></li><li><p>Theme switching</p></li><li><p>Language switching</p></li><li><p>Scroll reveal</p></li><li><p>EmailJS contact form</p></li><li><p>Back-to-top behavior</p></li></ul><h3><code inline="">i18n.js</code></h3><p>Contains English and Farsi translations and the language application logic.</p><h3><code inline="">assets/</code></h3><p>Contains visual and downloadable resources such as:</p><ul><li><p>Hero image</p></li><li><p>Project screenshots</p></li><li><p>Project video</p></li><li><p>Favicons</p></li><li><p>Apple touch icon</p></li><li><p>Resume</p></li></ul><hr><h2>Design Philosophy</h2><p>The portfolio follows a deliberately minimal architecture.</p><p>There is:</p><ul><li><p>No frontend framework</p></li><li><p>No backend server</p></li><li><p>No build pipeline</p></li><li><p>No dependency installation</p></li><li><p>No JavaScript framework</p></li></ul><p>The goal is to keep the portfolio easy to understand and deploy while still providing modern frontend behavior.</p><p>The project demonstrates that a static website can provide features such as localization, persistent themes, animations, responsive layouts, and external API integrations without requiring a large framework.</p><hr><h2>Developer Profile</h2><p>The portfolio presents a backend-oriented developer working primarily with:</p><p><strong>Django + Laravel</strong></p><p>Additional technologies represented in the portfolio include:</p><p><strong>Flask, FastAPI, JavaScript, PostgreSQL, MySQL, MongoDB, SQLite, Redis, Docker, Git, GitHub Actions, GitLab CI, GCP, and Cloudflare.</strong></p><p>The development approach described by the project emphasizes understandable, targeted code rather than unnecessary complexity.</p><hr><h2>Further Documentation</h2><p>As the project grows, the wiki can be expanded with dedicated pages:</p><ul><li><p>[[Architecture]]</p></li><li><p>[[Internationalization]]</p></li><li><p>[[Theme System]]</p></li><li><p>[[Contact Form]]</p></li><li><p>[[Projects]]</p></li><li><p>[[Deployment]]</p></li><li><p>[[Development Guide]]</p></li></ul><p>These pages can contain deeper implementation details without making the Home page unnecessarily large.</p><hr><h2>Repository</h2><p>The source code is available on GitHub:</p><p><strong>cmd-3324/Portfolio-</strong></p><p>The live portfolio is configured with the project's custom domain.</p><hr><h2>License</h2><p>This project is released under the <strong>MIT License</strong>.</p></body></html><!--EndFragment-->
</body>
</html>