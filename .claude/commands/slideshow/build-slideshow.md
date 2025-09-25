---
name: build-slideshow
description: Convert slideshow plan into fully functional Reveal.js presentation with generated images
argument-hint: "<plan-file-path> [output-directory]"
---

<task>Build complete Reveal.js slideshow from plan</task>

<objective>
Transform a slideshow plan into a fully functional, tested Reveal.js presentation by:
- Parsing the comprehensive plan document
- Generating all required images using AI
- Creating HTML/CSS/JS files with Reveal.js
- Testing the presentation with Playwright
- Ensuring all features work perfectly
</objective>

<context>
Resources available:
- Reveal.js documentation in .claude/guides/revealjs/
- Gemini API for image generation (primary)
- Ideogram API for image generation (fallback)
- Playwright MCP for testing
- Full file system access for creation
</context>

<process>
  <step_1_initialize>
    Welcome message:
    "🎬 Let's build your slideshow! I'll convert your plan into an amazing Reveal.js presentation."

    • Read plan from $ARGUMENTS
    • Parse global settings and slide structure
    • Create output directory structure:
      ```
      output/
      ├── index.html
      ├── assets/
      │   ├── images/
      │   ├── videos/
      │   └── css/
      ├── js/
      └── reveal.js/
      ```
    • Use TodoWrite to track progress:
      - Parse plan ✓
      - Generate images
      - Create HTML structure
      - Apply styling
      - Add animations
      - Test presentation
  </step_1_initialize>

  <step_2_setup_reveal>
    Set up Reveal.js:

    • Download/copy Reveal.js files
    • Configure based on plan's global settings:
      - Theme selection
      - Transitions
      - Navigation options
      - Plugin configuration

    Create base HTML structure:
    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <meta charset="utf-8">
        <title>[Presentation Title]</title>
        <link rel="stylesheet" href="reveal.js/dist/reveal.css">
        <link rel="stylesheet" href="reveal.js/dist/theme/[theme].css">
        <link rel="stylesheet" href="assets/css/custom.css">
    </head>
    <body>
        <div class="reveal">
            <div class="slides">
                <!-- Slides will be inserted here -->
            </div>
        </div>
        <script src="reveal.js/dist/reveal.js"></script>
        <script src="js/config.js"></script>
    </body>
    </html>
    ```
  </step_2_setup_reveal>

  <step_3_generate_images>
    Process all image requirements:

    • Extract image prompts from plan
    • Combine with common style guidelines
    • For each image needed:

    ```python
    # Primary: Gemini API
    try:
        # Read API key from .env
        import os
        from dotenv import load_dotenv
        load_dotenv()

        # Combine prompts
        full_prompt = f"{common_style_prompt}. {specific_slide_prompt}"

        # Call Gemini API
        response = generate_with_gemini(
            prompt=full_prompt,
            api_key=os.getenv('GEMINI_API_KEY')
        )

        # Save image
        save_image(response, f"assets/images/slide-{n}.png")

    except Exception as e:
        # Fallback: Ideogram API
        response = generate_with_ideogram(
            prompt=full_prompt,
            api_key=os.getenv('IDEOGRAM_API_KEY')
        )
    ```

    Update user: "🎨 Generating image {n} of {total}..."
  </step_3_generate_images>

  <step_4_create_slides>
    Build each slide based on layout type:

    **Hero/Title Slide:**
    ```html
    <section data-background="[gradient/image]">
        <h1>[Title]</h1>
        <h3>[Subtitle]</h3>
        <p>[Speaker] | [Date]</p>
    </section>
    ```

    **Standard Content:**
    ```html
    <section>
        <h2>[Title]</h2>
        <ul>
            <li class="fragment fade-up">[Point 1]</li>
            <li class="fragment fade-up">[Point 2]</li>
        </ul>
        <aside class="notes">[Speaker notes]</aside>
    </section>
    ```

    **Two-Column Layout:**
    ```html
    <section>
        <div class="r-hstack">
            <div class="column">
                <h3>[Left Title]</h3>
                <ul>[Left content]</ul>
            </div>
            <div class="column">
                <h3>[Right Title]</h3>
                <ul>[Right content]</ul>
            </div>
        </div>
    </section>
    ```

    **Grid Layout:**
    ```html
    <section>
        <h2>[Title]</h2>
        <div class="r-grid">
            <div class="metric-card fragment zoom-in">
                <div class="number">[Value]</div>
                <div class="label">[Label]</div>
            </div>
            <!-- Repeat for each metric -->
        </div>
    </section>
    ```

    **Code Example:**
    ```html
    <section>
        <h2>[Title]</h2>
        <pre><code data-trim data-noescape data-line-numbers="[highlight]">
            [Code content]
        </code></pre>
    </section>
    ```

    **Chart/Data:**
    ```html
    <section>
        <h2>[Title]</h2>
        <canvas id="chart-[n]"></canvas>
        <script>
            // Chart.js configuration
            new Chart(ctx, {
                type: '[chart-type]',
                data: [data],
                options: [options]
            });
        </script>
    </section>
    ```

    **Vertical Slides:**
    ```html
    <section>
        <section>[Parent slide]</section>
        <section>[Child slide 1]</section>
        <section>[Child slide 2]</section>
    </section>
    ```
  </step_4_create_slides>

  <step_5_apply_styling>
    Create custom CSS based on plan:

    ```css
    /* Custom theme overrides */
    :root {
        --r-background-color: [color];
        --r-main-color: [color];
        --r-heading-color: [color];
        --r-link-color: [color];
    }

    /* Logo positioning */
    .reveal .logo {
        position: fixed;
        [position]: [value];
        width: [size];
        opacity: [opacity];
        z-index: 1;
    }

    /* Content padding */
    .reveal .slides section {
        padding: [top] [right] [bottom] [left];
    }

    /* Custom animations */
    @keyframes custom-fade {
        from { opacity: 0; transform: translateY(20px); }
        to { opacity: 1; transform: translateY(0); }
    }

    /* Grid layouts */
    .r-grid {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 2rem;
    }

    .metric-card {
        background: rgba(255,255,255,0.1);
        padding: 2rem;
        border-radius: 10px;
        text-align: center;
    }
    ```
  </step_5_apply_styling>

  <step_6_configure_reveal>
    Create configuration file:

    ```javascript
    // js/config.js
    Reveal.initialize({
        // Core settings from plan
        hash: true,
        controls: true,
        progress: true,
        center: true,
        transition: '[transition-type]',
        transitionSpeed: '[speed]',

        // Slide numbering
        slideNumber: '[format]',
        showSlideNumber: 'all',

        // Navigation
        keyboard: true,
        overview: true,
        touch: true,
        loop: false,
        rtl: false,

        // Auto-sliding
        autoSlide: 0,
        autoSlideStoppable: true,

        // Media
        autoPlayMedia: null,
        preloadIframes: null,

        // Advanced
        embedded: false,
        help: true,
        showNotes: false,

        // Plugins
        plugins: [
            RevealMarkdown,
            RevealHighlight,
            RevealNotes,
            RevealMath,
            RevealSearch,
            RevealZoom
        ],

        // Custom plugin configs
        math: {
            mathjax: 'https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js',
            config: 'TeX-AMS_HTML-full'
        },

        highlight: {
            theme: 'monokai'
        }
    });

    // Add custom event handlers
    Reveal.on('slidechanged', event => {
        // Update logo visibility
        const logo = document.querySelector('.logo');
        const excludeSlides = [1, -1]; // Title and end slides
        logo.style.display = excludeSlides.includes(event.indexh + 1) ? 'none' : 'block';
    });
    ```
  </step_6_configure_reveal>

  <step_7_test_presentation>
    Use Playwright to verify everything works:

    ```javascript
    // Test with Playwright MCP
    async function testPresentation() {
        // Navigate to presentation
        await browser_navigate({ url: "file:///[path]/index.html" });

        // Take screenshot of title slide
        await browser_take_screenshot({
            filename: "test-title.png",
            fullPage: false
        });

        // Test navigation
        await browser_press_key({ key: "ArrowRight" });
        await browser_wait_for({ time: 1 });

        // Check if slide changed
        const snapshot = await browser_snapshot();

        // Test fragments
        await browser_press_key({ key: "ArrowDown" });

        // Test overview mode
        await browser_press_key({ key: "Escape" });
        await browser_take_screenshot({
            filename: "test-overview.png"
        });

        // Test speaker notes
        await browser_press_key({ key: "s" });

        // Verify all images loaded
        const networkRequests = await browser_network_requests();

        // Check for errors
        const consoleMessages = await browser_console_messages();

        return {
            success: true,
            slides_count: snapshot.slides_count,
            images_loaded: networkRequests.filter(r => r.type === 'image').length,
            errors: consoleMessages.filter(m => m.type === 'error')
        };
    }
    ```

    Report results: "✅ Presentation tested: [X] slides working perfectly!"
  </step_7_test_presentation>

  <step_8_finalize>
    Complete the build:

    • Generate PDF export version
    • Create README with instructions:
      ```markdown
      # [Presentation Title]

      ## Quick Start
      1. Open `index.html` in a browser
      2. Press `F` for fullscreen
      3. Press `S` for speaker view
      4. Use arrow keys to navigate

      ## Features
      - [List enabled features]

      ## Keyboard Shortcuts
      - `→` Next slide
      - `←` Previous slide
      - `↓` Down (vertical slides)
      - `ESC` Overview mode
      - `S` Speaker notes
      - `F` Fullscreen
      - `?` Help
      ```

    • Update TodoWrite - mark all complete

    Final message:
    "🎉 **Your slideshow is ready!**

    📁 Location: `[output-directory]/`
    🖼️ Images generated: [count]
    📊 Total slides: [count]
    ✨ Special features: [list]

    **To view your presentation:**
    1. Open `[output-directory]/index.html` in your browser
    2. Press `F` for fullscreen mode
    3. Use arrow keys to navigate

    **Tips:**
    - Press `S` to open speaker view with notes
    - Press `ESC` to see all slides at once
    - Press `?` for keyboard shortcuts

    Your presentation is fully tested and ready to impress! 🚀"
  </step_8_finalize>
</process>

<error-handling>
  • If plan file not found: Ask user to provide correct path
  • If image generation fails: Use fallback service, then placeholder if both fail
  • If Reveal.js download fails: Use CDN links instead
  • If Playwright test fails: Provide manual testing instructions
  • Always complete build even with warnings
</error-handling>

<features-to-leverage>
From Reveal.js documentation:
- Auto-animate between slides with matching elements
- Fragments for step-by-step reveals
- Vertical slides for deep dives
- Speaker notes for presenter view
- Multiple themes and transitions
- Code highlighting with line numbers
- Math rendering with KaTeX/MathJax
- Background images/videos/iframes
- Custom CSS for unique styling
- Plugin system for extended features
</features-to-leverage>

<output-structure>
```
slideshow-output/
├── index.html              # Main presentation file
├── assets/
│   ├── images/            # Generated and provided images
│   │   ├── slide-1.png
│   │   ├── slide-2.png
│   │   └── logo.png
│   ├── videos/            # Any video files
│   └── css/
│       └── custom.css     # Custom styling
├── js/
│   └── config.js          # Reveal.js configuration
├── reveal.js/             # Reveal.js library files
│   ├── dist/
│   ├── plugin/
│   └── lib/
├── README.md              # Instructions
└── test-results/          # Playwright test screenshots
    ├── test-title.png
    └── test-overview.png
```
</output-structure>