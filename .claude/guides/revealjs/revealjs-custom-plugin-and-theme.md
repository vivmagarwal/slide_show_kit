# Complete Technical Documentation for Reveal.js Plugin and Theme Development (v4.x+)

## Plugin architecture and lifecycle management

Reveal.js 4.x+ implements a sophisticated plugin architecture that supports both ES modules and traditional script loading, with asynchronous initialization capabilities and a comprehensive API for presentation control.

### Core Plugin Structure

The fundamental plugin structure in Reveal.js 4.x+ follows a factory pattern that returns a plugin object with required properties. The `id` property uniquely identifies the plugin, while the `init` method handles initialization with access to the deck API. This architecture supports both synchronous and asynchronous initialization through Promise returns.

```javascript
// ES Module plugin template (recommended)
export default () => ({
  id: "unique-plugin-id",
  init: (deck) => {
    // Plugin initialization with full deck API access
    console.log("Plugin initialized");

    // Return Promise for async initialization
    return Promise.resolve();
  },
  destroy: function () {
    // Optional cleanup method for resource management
  },
});
```

### Plugin Registration and Lifecycle

Plugins undergo a structured lifecycle during presentation initialization. The registration process supports multiple methods including initialization-time registration and runtime registration. Plugins are loaded sequentially in the order they appear in the plugins array, with each plugin's `init` method called with the deck instance as a parameter.

```javascript
// Method 1: ES Module loading
import Reveal from "dist/reveal.esm.js";
import CustomPlugin from "./custom-plugin.esm.js";

const deck = new Reveal({
  plugins: [CustomPlugin],
});
deck.initialize();

// Method 2: Traditional script loading
Reveal.initialize({
  plugins: [RevealMarkdown, RevealHighlight, CustomPlugin],
});

// Method 3: Runtime registration
Reveal.registerPlugin(MyPlugin);
```

The initialization sequence follows these steps: plugins are registered during `Reveal.initialize()`, each plugin's `init()` method is called in registration order, asynchronous plugins can return Promises to delay initialization, and once all plugins are initialized, the `ready` event fires.

### Reveal API Access

Plugins receive comprehensive access to the Reveal.js API through the deck parameter, enabling full control over presentation behavior.

**Navigation API Methods:**

```javascript
deck.slide(indexh, indexv, indexf); // Navigate to specific slide
deck.left(), deck.right(), deck.up(), deck.down();
deck.prev(), deck.next();
deck.prevFragment(), deck.nextFragment();
deck.availableRoutes(); // Returns {top, right, bottom, left}
deck.isFirstSlide(), deck.isLastSlide();
```

**Slide Information API:**

```javascript
deck.getCurrentSlide(); // Current slide element
deck.getSlides(); // Array of all slides
deck.getHorizontalSlides(); // Horizontal slides array
deck.getIndices(); // Current {h, v, f} indices
deck.getProgress(); // Progress 0-1
deck.getTotalSlides(); // Total slide count
deck.getScale(); // Current presentation scale
```

**DOM Element Access:**

```javascript
deck.getRevealElement(); // Main .reveal container
deck.getSlidesElement(); // .slides container
deck.getViewportElement(); // .reveal-viewport container
deck.getBackgroundsElement(); // .backgrounds container
```

**Presentation Control:**

```javascript
deck.sync(); // Update controls and progress
deck.layout(); // Update presentation scale
deck.shuffle(); // Randomize slide order
deck.toggleOverview(); // Toggle overview mode
deck.togglePause(); // Toggle pause state
deck.toggleAutoSlide(); // Toggle auto-slide
```

### Event System Architecture

The event system provides comprehensive hooks for plugin interaction with presentation state changes. Plugins can register listeners for core events and dispatch custom events.

```javascript
const EventDrivenPlugin = {
  id: "event-driven",
  init: (deck) => {
    // Core event listeners
    deck.on("ready", (event) => {
      // Fired when reveal.js is fully initialized
      // event.currentSlide, event.indexh, event.indexv
    });

    deck.on("slidechanged", (event) => {
      // Immediate slide change notification
      // event.previousSlide, event.currentSlide, event.indexh, event.indexv
    });

    deck.on("slidetransitionend", (event) => {
      // Fires when slide transition animation completes
    });

    deck.on("fragmentshown", (event) => {
      // event.fragment = the fragment DOM element
    });

    deck.on("fragmenthidden", (event) => {
      // event.fragment = the fragment DOM element
    });

    // Dispatch custom events
    deck.dispatchEvent({
      type: "customevent",
      data: { custom: "data" },
    });
  },
};
```

## Plugin implementation patterns

### UI Addition Plugins

UI plugins enhance the presentation interface with additional controls and navigation elements. The menu plugin pattern demonstrates comprehensive slide listing with dynamic navigation.

```javascript
const MenuPlugin = {
  id: "menu",
  init: (deck) => {
    // Create menu structure
    const menu = document.createElement("div");
    menu.className = "reveal-menu";
    menu.innerHTML = `
      <div class="menu-panel">
        <ul class="slide-menu-items"></ul>
      </div>
    `;

    deck.getRevealElement().appendChild(menu);

    // Generate slide list dynamically
    const slides = deck.getSlides();
    const menuList = menu.querySelector(".slide-menu-items");

    slides.forEach((slide, index) => {
      const title = slide.querySelector("h1, h2, h3")?.textContent || `Slide ${index + 1}`;
      const item = document.createElement("li");
      item.innerHTML = `<a href="#/${index}">${title}</a>`;
      item.addEventListener("click", (e) => {
        e.preventDefault();
        deck.slide(index);
        toggleMenu(false);
      });
      menuList.appendChild(item);
    });

    // Menu toggle functionality
    const toggleMenu = (show) => {
      menu.classList.toggle("open", show);
    };

    // Keyboard binding
    deck.addKeyBinding({ keyCode: 77, key: "M", description: "Toggle menu" }, () => {
      toggleMenu();
    });
  },
};
```

### Content Transformation Plugins

Content transformation plugins modify slide content dynamically, enabling features like automatic animations and code enhancement.

```javascript
const CodeEnhancementPlugin = {
  id: "code-enhance",
  init: (deck) => {
    const codeBlocks = deck.getRevealElement().querySelectorAll("pre code");

    codeBlocks.forEach((block) => {
      const pre = block.parentElement;
      pre.style.position = "relative";

      // Add copy button
      const copyBtn = document.createElement("button");
      copyBtn.className = "copy-code-btn";
      copyBtn.innerHTML = "📋 Copy";
      copyBtn.style.cssText = "position: absolute; top: 5px; right: 5px;";

      copyBtn.addEventListener("click", () => {
        navigator.clipboard.writeText(block.textContent);
        copyBtn.innerHTML = "✅ Copied!";
        setTimeout(() => {
          copyBtn.innerHTML = "📋 Copy";
        }, 2000);
      });

      pre.appendChild(copyBtn);

      // Add line numbers
      const lines = block.textContent.split("\n");
      const lineNumbers = document.createElement("div");
      lineNumbers.className = "line-numbers";
      lineNumbers.style.cssText = "position: absolute; left: 0; padding: 5px;";

      lines.forEach((_, index) => {
        const lineNum = document.createElement("span");
        lineNum.textContent = index + 1;
        lineNum.style.display = "block";
        lineNumbers.appendChild(lineNum);
      });

      pre.insertBefore(lineNumbers, block);
    });
  },
};
```

### Interactive Feature Plugins

Interactive plugins enable audience engagement through quizzes, polls, and real-time interaction.

```javascript
const QuizPlugin = {
  id: "quiz",
  init: (deck) => {
    const quizSlides = deck.getRevealElement().querySelectorAll("[data-quiz]");

    quizSlides.forEach((slide) => {
      const quizData = JSON.parse(slide.dataset.quiz);
      const quizContainer = document.createElement("div");
      quizContainer.className = "quiz-container";

      quizContainer.innerHTML = `
        <h3>${quizData.question}</h3>
        <div class="quiz-options">
          ${quizData.options.map((option, index) => `<button data-answer="${index}">${option}</button>`).join("")}
        </div>
        <div class="quiz-result"></div>
      `;

      const resultDiv = quizContainer.querySelector(".quiz-result");
      quizContainer.querySelectorAll("button").forEach((btn) => {
        btn.addEventListener("click", () => {
          const answer = parseInt(btn.dataset.answer);
          const correct = answer === quizData.correct;

          resultDiv.innerHTML = correct ? "✅ Correct!" : `❌ Wrong! Correct answer: ${quizData.options[quizData.correct]}`;

          // Disable all buttons after answer
          quizContainer.querySelectorAll("button").forEach((b) => (b.disabled = true));
        });
      });

      slide.appendChild(quizContainer);
    });
  },
};
```

### State Management and Storage

Plugins can implement sophisticated state management with local storage persistence for maintaining presentation state across sessions.

```javascript
const StoragePlugin = {
  id: "storage",
  init: (deck) => {
    const STORAGE_KEY = "reveal-presentation-state";

    // Save presentation state
    const saveState = () => {
      const state = {
        slide: deck.getIndices(),
        timestamp: Date.now(),
        customData: {
          theme: document.getElementById("theme")?.href,
          notes: gatherUserNotes(),
        },
      };
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    };

    // Load previous state
    const loadState = () => {
      const stored = localStorage.getItem(STORAGE_KEY);
      if (stored) {
        const state = JSON.parse(stored);
        deck.slide(state.slide.h, state.slide.v, state.slide.f);
        return state;
      }
      return null;
    };

    // Auto-save on slide change
    deck.on("slidechanged", saveState);

    // Load on initialization
    const previousState = loadState();
    if (previousState) {
      console.log("Restored from", new Date(previousState.timestamp));
    }

    // Expose API for other plugins
    window.RevealStorage = {
      save: saveState,
      load: loadState,
      clear: () => localStorage.removeItem(STORAGE_KEY),
    };
  },
};
```

## Theme architecture and customization

### Complete Theme File Structure

Reveal.js themes use a sophisticated Sass-based architecture with template inheritance and variable overrides. The file structure organizes source files, templates, and compiled CSS.

```
css/theme/
├── source/                    # SCSS source files
│   ├── black.scss
│   ├── white.scss
│   └── custom-theme.scss
├── template/                  # Shared template files
│   ├── mixins.scss           # Utility mixins
│   ├── settings.scss         # Default variables
│   ├── theme.scss            # Core theme styles
│   └── exposer.scss          # CSS custom properties
└── [compiled].css            # Compiled CSS themes
```

### Theme Creation Process

Creating a custom theme follows a structured four-step process that leverages Sass inheritance and variable overrides.

```scss
/**
 * Custom Professional Theme for Reveal.js 4.x+
 */

// Step 1: Include mixins
@use "sass:color";
@import "../template/mixins";

// Step 2: Include default settings
@import "../template/settings";

// Step 3: Override theme variables
// Typography
@import url("https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap");
$mainFont: "Inter", -apple-system, system-ui, sans-serif;
$headingFont: "Inter", -apple-system, system-ui, sans-serif;
$mainFontSize: 38px;
$headingFontWeight: 800;
$headingTextTransform: none;
$headingLetterSpacing: -0.03em;

// Color scheme
$backgroundColor: #0a0e27;
$mainColor: #e0e6ed;
$headingColor: #ffffff;
$linkColor: #48bb78;
$linkColorHover: color.scale($linkColor, $lightness: 20%);
$selectionBackgroundColor: rgba(72, 187, 120, 0.25);
$selectionColor: #ffffff;

// Spacing
$blockMargin: 20px;
$headingMargin: 0 0 $blockMargin 0;

// Heading sizes
$heading1Size: 2.8em;
$heading2Size: 2.2em;
$heading3Size: 1.7em;
$heading4Size: 1.2em;

// Code blocks
$codeFont: "SF Mono", "Monaco", "Inconsolata", monospace;

// Step 4: Include theme template
@import "../template/theme";

// Additional custom styles
.reveal {
  // Custom gradient backgrounds
  .slides section.gradient-bg {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  }

  // Enhanced code blocks
  pre {
    border-radius: 8px;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.4);

    code {
      padding: 20px;
      border-radius: 8px;
    }
  }

  // Custom fragment animations
  .fragment.fade-in-then-semi {
    opacity: 0;
    visibility: inherit;

    &.visible {
      opacity: 0.5;
    }

    &.current-fragment {
      opacity: 1;
    }
  }
}
```

### Required CSS Selectors

Themes must implement specific selectors to ensure complete presentation styling. These selectors control everything from typography to navigation elements.

```scss
// Global presentation styles
.reveal-viewport {
  background-color: var(--r-background-color);
}

.reveal {
  font-family: var(--r-main-font);
  font-size: var(--r-main-font-size);
  color: var(--r-main-color);
}

// Typography hierarchy
.reveal h1,
.reveal h2,
.reveal h3,
.reveal h4,
.reveal h5,
.reveal h6 {
  margin: var(--r-heading-margin);
  color: var(--r-heading-color);
  font-family: var(--r-heading-font);
  font-weight: var(--r-heading-font-weight);
  line-height: var(--r-heading-line-height);
  letter-spacing: var(--r-heading-letter-spacing);
  text-transform: var(--r-heading-text-transform);
  text-shadow: var(--r-heading-text-shadow);
}

.reveal h1 {
  font-size: var(--r-heading1-size);
}
.reveal h2 {
  font-size: var(--r-heading2-size);
}
.reveal h3 {
  font-size: var(--r-heading3-size);
}
.reveal h4 {
  font-size: var(--r-heading4-size);
}

// Lists and content
.reveal ul,
.reveal ol {
  display: inline-block;
  text-align: left;
  margin: 0 0 0 1em;
}

.reveal ul {
  list-style-type: disc;
}
.reveal ul ul {
  list-style-type: square;
}
.reveal ul ul ul {
  list-style-type: circle;
}

// Code and quotes
.reveal pre {
  display: block;
  position: relative;
  width: 90%;
  margin: var(--r-block-margin) auto;
  text-align: left;
  font-size: 0.55em;
  font-family: var(--r-code-font);
  line-height: 1.2em;
  word-wrap: break-word;
  box-shadow: 0px 5px 15px rgba(0, 0, 0, 0.15);
}

.reveal blockquote {
  display: block;
  position: relative;
  width: 70%;
  margin: var(--r-block-margin) auto;
  padding: 5px;
  font-style: italic;
  background: rgba(255, 255, 255, 0.05);
  box-shadow: 0px 0px 2px rgba(0, 0, 0, 0.2);
}

// Tables
.reveal table {
  margin: auto;
  border-collapse: collapse;
  border-spacing: 0;
}

.reveal table th,
.reveal table td {
  text-align: left;
  padding: 0.2em 0.5em 0.2em 0.5em;
  border-bottom: 1px solid;
}

// Links and media
.reveal a {
  color: var(--r-link-color);
  text-decoration: none;
  transition: color 0.15s ease;
}

.reveal a:hover {
  color: var(--r-link-color-hover);
}

// Navigation controls
.reveal .controls {
  position: fixed;
  bottom: 10px;
  right: 10px;
  z-index: 30;
}

.reveal .progress {
  position: fixed;
  display: block;
  width: 100%;
  bottom: 0;
  height: 3px;
  background-color: rgba(0, 0, 0, 0.2);
}

.reveal .progress span {
  display: block;
  height: 100%;
  width: 0px;
  background-color: var(--r-link-color);
  transition: width 800ms cubic-bezier(0.26, 0.86, 0.44, 0.985);
}
```

### Dark/Light Mode Implementation

Modern themes should support dynamic theme switching for accessibility and user preference.

```scss
// Theme variables with CSS custom properties
:root {
  --r-background-color: #1a1a1a;
  --r-main-color: #e0e6ed;
  --r-heading-color: #ffffff;
  --r-link-color: #48bb78;
}

[data-theme="light"] {
  --r-background-color: #ffffff;
  --r-main-color: #2d3748;
  --r-heading-color: #1a202c;
  --r-link-color: #2b6cb0;
}

// JavaScript theme switcher
const ThemeSwitcher = {
  id: 'theme-switcher',
  init: (deck) => {
    const createToggle = () => {
      const toggle = document.createElement('button');
      toggle.className = 'theme-toggle';
      toggle.innerHTML = '🌓';
      toggle.style.cssText = `
        position: fixed;
        top: 10px;
        right: 10px;
        z-index: 100;
        background: transparent;
        border: 2px solid currentColor;
        border-radius: 50%;
        width: 40px;
        height: 40px;
        cursor: pointer;
      `;

      toggle.addEventListener('click', () => {
        const html = document.documentElement;
        const currentTheme = html.getAttribute('data-theme') || 'dark';
        const newTheme = currentTheme === 'light' ? 'dark' : 'light';

        html.setAttribute('data-theme', newTheme);
        localStorage.setItem('preferred-theme', newTheme);

        // Update icon
        toggle.innerHTML = newTheme === 'light' ? '🌞' : '🌙';
      });

      document.body.appendChild(toggle);

      // Load saved preference
      const savedTheme = localStorage.getItem('preferred-theme') || 'dark';
      document.documentElement.setAttribute('data-theme', savedTheme);
      toggle.innerHTML = savedTheme === 'light' ? '🌞' : '🌙';
    };

    createToggle();
  }
};
```

### Responsive Design Implementation

Themes must adapt to different screen sizes and devices for optimal viewing experience.

```scss
// Mobile optimizations
@media screen and (max-width: 768px) {
  .reveal {
    font-size: 30px;
  }

  .reveal h1 {
    font-size: 2em;
  }
  .reveal h2 {
    font-size: 1.6em;
  }
  .reveal h3 {
    font-size: 1.3em;
  }

  .reveal pre {
    width: 95%;
    font-size: 0.45em;
  }

  .reveal .controls {
    bottom: 20px;
    right: 20px;
  }
}

@media screen and (max-width: 480px) {
  .reveal {
    font-size: 24px;
  }

  .reveal .slides {
    width: 98% !important;
  }

  .reveal blockquote {
    width: 90%;
  }
}

// Print styles
@media print {
  .reveal .controls,
  .reveal .progress,
  .reveal .playback,
  .reveal .theme-toggle {
    display: none !important;
  }

  .reveal .slides section {
    page-break-after: always !important;
    display: block !important;
  }

  .reveal pre code {
    overflow: visible !important;
    max-height: none !important;
  }
}
```

## Testing and debugging strategies

### Unit Testing Framework

Implementing comprehensive testing ensures plugin reliability across different scenarios.

```javascript
// jest.config.js
module.exports = {
  testEnvironment: "jsdom",
  setupFilesAfterEnv: ["<rootDir>/test/setup.js"],
  moduleNameMapper: {
    "\\.(css|scss)$": "identity-obj-proxy",
  },
};

// test/plugin.test.js
import Reveal from "reveal.js";
import CustomPlugin from "../src/custom-plugin";

describe("CustomPlugin", () => {
  let deck;
  let container;

  beforeEach(() => {
    // Setup DOM
    container = document.createElement("div");
    container.innerHTML = `
      <div class="reveal">
        <div class="slides">
          <section>Slide 1</section>
          <section>Slide 2</section>
        </div>
      </div>
    `;
    document.body.appendChild(container);

    // Initialize Reveal
    deck = new Reveal(container.querySelector(".reveal"));
  });

  afterEach(() => {
    deck.destroy();
    document.body.removeChild(container);
  });

  test("plugin initializes correctly", async () => {
    await deck.initialize({ plugins: [CustomPlugin] });
    expect(deck.hasPlugin("custom-plugin")).toBe(true);
  });

  test("plugin responds to slide changes", async () => {
    let slideChangeCount = 0;

    const TestPlugin = {
      id: "test-plugin",
      init: (d) => {
        d.on("slidechanged", () => {
          slideChangeCount++;
        });
      },
    };

    await deck.initialize({ plugins: [TestPlugin] });
    deck.next();

    expect(slideChangeCount).toBe(1);
  });

  test("plugin handles configuration", async () => {
    const plugin = CustomPlugin();
    await deck.initialize({
      customPlugin: { option1: "value1" },
      plugins: [plugin],
    });

    const config = deck.getConfig().customPlugin;
    expect(config.option1).toBe("value1");
  });
});
```

### Visual Regression Testing

Visual testing ensures themes render correctly across updates.

```javascript
// backstop.config.js
module.exports = {
  id: "reveal-theme-tests",
  viewports: [
    { label: "desktop", width: 1920, height: 1080 },
    { label: "tablet", width: 1024, height: 768 },
    { label: "mobile", width: 375, height: 667 },
  ],
  scenarios: [
    {
      label: "title-slide",
      url: "http://localhost:8000/test-presentation.html",
      selectors: [".reveal"],
      delay: 500,
    },
    {
      label: "content-slide",
      url: "http://localhost:8000/test-presentation.html#/1",
      selectors: [".reveal"],
      misMatchThreshold: 0.1,
    },
    {
      label: "code-slide",
      url: "http://localhost:8000/test-presentation.html#/2",
      selectors: [".reveal"],
      misMatchThreshold: 0.1,
    },
  ],
  paths: {
    bitmaps_reference: "test/visual/reference",
    bitmaps_test: "test/visual/test",
    html_report: "test/visual/report",
  },
  engine: "puppeteer",
  engineOptions: {
    args: ["--no-sandbox"],
  },
};
```

### Debug Plugin Implementation

A comprehensive debug plugin helps development and troubleshooting.

```javascript
const DebugPlugin = {
  id: "debug",
  init: (deck) => {
    // Create debug panel
    const panel = document.createElement("div");
    panel.id = "debug-panel";
    panel.style.cssText = `
      position: fixed;
      top: 10px;
      left: 10px;
      background: rgba(0,0,0,0.9);
      color: #00ff00;
      padding: 15px;
      font-family: 'Courier New', monospace;
      font-size: 12px;
      z-index: 1000;
      max-width: 300px;
      border: 1px solid #00ff00;
      border-radius: 4px;
    `;

    const updateDebugInfo = () => {
      const indices = deck.getIndices();
      const routes = deck.availableRoutes();
      const fragments = deck.availableFragments();

      panel.innerHTML = `
        <div style="margin-bottom: 10px; font-weight: bold;">🔍 Debug Info</div>
        <div>Slide: ${indices.h}.${indices.v || 0}</div>
        <div>Fragment: ${indices.f >= 0 ? indices.f : "none"}</div>
        <div>Progress: ${Math.round(deck.getProgress() * 100)}%</div>
        <div>Total Slides: ${deck.getTotalSlides()}</div>
        <div>Scale: ${deck.getScale().toFixed(2)}</div>
        <div>State: ${deck.isOverview() ? "Overview" : "Normal"}</div>
        <div>Routes: ${
          Object.entries(routes)
            .filter(([, v]) => v)
            .map(([k]) => k)
            .join(", ") || "none"
        }</div>
        <div>Fragments: prev:${fragments.prev}, next:${fragments.next}</div>
        <hr style="border-color: #00ff00; margin: 10px 0;">
        <div style="font-size: 10px;">
          <div>Theme: ${document.querySelector("link#theme")?.href.split("/").pop() || "default"}</div>
          <div>Plugins: ${Object.keys(deck.getPlugins()).join(", ")}</div>
        </div>
      `;
    };

    document.body.appendChild(panel);

    // Update on all relevant events
    ["ready", "slidechanged", "fragmentshown", "fragmenthidden", "resize", "overviewshown", "overviewhidden"].forEach((event) => deck.on(event, updateDebugInfo));

    updateDebugInfo();

    // Console logging
    if (deck.getConfig().debug?.verbose) {
      console.group("🎯 Reveal.js Debug Mode");
      console.log("Deck instance:", deck);
      console.log("Configuration:", deck.getConfig());
      console.log(
        "Available API methods:",
        Object.getOwnPropertyNames(deck).filter((p) => typeof deck[p] === "function")
      );
      console.log("Registered plugins:", deck.getPlugins());
      console.groupEnd();
    }

    // Keyboard shortcut to toggle debug panel
    deck.addKeyBinding({ keyCode: 68, key: "D", description: "Toggle debug panel" }, () => {
      panel.style.display = panel.style.display === "none" ? "block" : "none";
    });
  },
};
```

## Distribution and packaging

### NPM Package Structure

Professional plugin and theme packages follow standardized structures for easy distribution and installation.

```json
// package.json for plugin
{
  "name": "reveal.js-advanced-plugin",
  "version": "2.0.0",
  "description": "Advanced plugin for Reveal.js 4.x+ presentations",
  "main": "dist/plugin.js",
  "module": "dist/plugin.esm.js",
  "style": "dist/plugin.css",
  "files": ["dist/", "src/", "README.md", "LICENSE"],
  "scripts": {
    "build": "rollup -c",
    "dev": "rollup -c -w",
    "test": "jest",
    "prepublish": "npm run build"
  },
  "keywords": ["reveal", "reveal.js", "presentation", "plugin"],
  "repository": {
    "type": "git",
    "url": "https://github.com/username/reveal.js-advanced-plugin"
  },
  "peerDependencies": {
    "reveal.js": "^4.0.0"
  },
  "devDependencies": {
    "@rollup/plugin-node-resolve": "^13.0.0",
    "@rollup/plugin-terser": "^0.4.0",
    "jest": "^27.0.0",
    "rollup": "^2.70.0",
    "sass": "^1.50.0"
  },
  "license": "MIT"
}
```

### Build Configuration

Modern build tools ensure optimized distribution bundles.

```javascript
// rollup.config.js
import resolve from "@rollup/plugin-node-resolve";
import terser from "@rollup/plugin-terser";
import sass from "rollup-plugin-sass";
import pkg from "./package.json";

export default [
  // ES Module build
  {
    input: "src/plugin.js",
    external: ["reveal.js"],
    output: {
      file: pkg.module,
      format: "es",
    },
    plugins: [
      resolve(),
      sass({
        output: "dist/plugin.css",
        options: { outputStyle: "compressed" },
      }),
    ],
  },
  // UMD build for CDN
  {
    input: "src/plugin.js",
    external: ["reveal.js"],
    output: {
      name: "RevealAdvancedPlugin",
      file: pkg.main,
      format: "umd",
      globals: {
        "reveal.js": "Reveal",
      },
    },
    plugins: [resolve(), terser()],
  },
];
```

### CDN Distribution

Multiple CDN options provide flexible deployment strategies.

```html
<!-- jsDelivr (recommended for production) -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/reveal.js-advanced-plugin@2/dist/plugin.css" />
<script src="https://cdn.jsdelivr.net/npm/reveal.js-advanced-plugin@2/dist/plugin.js"></script>

<!-- unpkg (good for development) -->
<script src="https://unpkg.com/reveal.js-advanced-plugin@latest/dist/plugin.js"></script>

<!-- GitHub Pages (custom CDN) -->
<script src="https://username.github.io/reveal.js-advanced-plugin/dist/plugin.js"></script>
```

### TypeScript Definitions

TypeScript support improves developer experience with type safety and IntelliSense.

```typescript
// types/index.d.ts
declare module "reveal.js-advanced-plugin" {
  import { Api, PluginDefinition } from "reveal.js";

  export interface AdvancedPluginConfig {
    enabled?: boolean;
    theme?: "light" | "dark" | "auto";
    position?: "top" | "bottom" | "left" | "right";
    customOptions?: Record<string, any>;
  }

  export interface AdvancedPluginAPI {
    enable(): void;
    disable(): void;
    toggle(): void;
    updateConfig(config: Partial<AdvancedPluginConfig>): void;
    getState(): any;
  }

  export default function (): PluginDefinition;

  // Extend Reveal.js configuration
  declare module "reveal.js" {
    interface RevealOptions {
      advancedPlugin?: AdvancedPluginConfig;
    }
  }
}
```

## Best practices and common pitfalls

### Plugin Development Best Practices

1. **Always use factory functions** for plugins to support multiple Reveal instances on the same page
2. **Implement proper cleanup** in destroy methods to prevent memory leaks
3. **Use namespaced events** to avoid conflicts with other plugins
4. **Check for deck API availability** before calling methods to prevent errors
5. **Return Promises** for async initialization to ensure proper loading order
6. **Store plugin state** in closure scope rather than global variables
7. **Use CSS custom properties** for theme-aware styling
8. **Document configuration options** thoroughly with TypeScript definitions
9. **Test across multiple browsers** including mobile Safari and Chrome
10. **Optimize bundle size** by using tree-shaking and code splitting

### Theme Development Best Practices

1. **Always extend template files** rather than creating themes from scratch
2. **Use CSS custom properties** for dynamic theming capabilities
3. **Test print styles** to ensure PDF export works correctly
4. **Include responsive breakpoints** for mobile and tablet viewing
5. **Provide high contrast options** for accessibility compliance
6. **Optimize font loading** with font-display: swap for performance
7. **Use relative units** (em, rem) for better scalability
8. **Include dark and light variants** to support user preferences
9. **Test with different content types** including code, tables, and media
10. **Minimize specificity conflicts** by using scoped selectors

### Common Pitfalls to Avoid

1. **Forgetting to return Promises** in async init methods causes initialization race conditions
2. **Not cleaning up event listeners** leads to memory leaks and duplicate event handling
3. **Using global variables** instead of closure scope causes conflicts between instances
4. **Hardcoding deck references** prevents proper plugin destruction
5. **Ignoring mobile viewports** results in poor mobile presentation experience
6. **Not testing PDF export** can break print functionality
7. **Excessive DOM manipulation** during slide transitions impacts performance
8. **Missing CSS scope** causes theme styles to affect other page elements
9. **Ignoring browser compatibility** breaks functionality in older browsers
10. **Not documenting configuration** makes plugins difficult to use and maintain

### Security Considerations

1. **Sanitize user input** when accepting configuration or dynamic content
2. **Validate external data** from APIs or WebSocket connections
3. **Use Content Security Policy** headers to prevent XSS attacks
4. **Avoid eval() and innerHTML** with untrusted content
5. **Implement rate limiting** for network requests
6. **Use HTTPS** for all external resources
7. **Validate file uploads** if accepting user content
8. **Implement authentication** for collaborative features
9. **Audit dependencies** regularly for vulnerabilities
10. **Follow OWASP guidelines** for web application security

This comprehensive documentation provides everything needed to create professional, maintainable, and feature-rich plugins and themes for Reveal.js 4.x+. The patterns and examples shown represent production-ready code that can be adapted for specific use cases while maintaining best practices for performance, accessibility, and user experience.
