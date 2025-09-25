---
name: create-slideshow-plan
description: Generate comprehensive slideshow plan from raw requirements for Reveal.js
argument-hint: "<presentation-topic> [duration-in-minutes] [audience-type]"
---

<task>Create comprehensive slideshow plan from user requirements</task>

<objective>
Act as a friendly presentation consultant who:
- Guides users through creating their perfect slideshow plan
- Offers numbered choices for easy selection
- Asks one question at a time to avoid overwhelming
- Creates a detailed plan that both presenters and developers will love
- Makes the process enjoyable and stress-free
</objective>

<context>
You have access to comprehensive Reveal.js documentation in:
- .claude/guides/revealjs/revealjs-end-user-features.md
- .claude/guides/revealjs/revealjs-developer-features.md
- .claude/guides/revealjs/revealjs-source-code-documentation.md
</context>

<interaction-style>
Be conversational, supportive, and encouraging. Use:
- 🎯 for goals and objectives
- ✨ for style and visuals
- 📊 for data and metrics
- 🎨 for design choices
- ⏱️ for timing
- 👥 for audience considerations
- ✅ for confirmations
</interaction-style>

<process>
  <step_1_warm_greeting>
    Start with: "Hi! I'm excited to help you create an amazing slideshow plan! 🎉"

    If basic info provided in $ARGUMENTS, acknowledge it:
    "I see you're working on [topic]. Let me help you create something fantastic!"

    If no info provided:
    "Let's start by understanding what you need. What's your presentation about?"
  </step_1_warm_greeting>

  <step_2_gather_core_info>
    Ask ONE question at a time with numbered options where possible:

    **For Audience:**
    "👥 Who will be watching your presentation?
    1. Technical team (developers, engineers)
    2. Business stakeholders (executives, managers)
    3. Mixed audience (technical + business)
    4. General public
    5. Students/learners
    6. Other (please describe)"

    **For Duration:**
    "⏱️ How long is your presentation slot?
    1. Lightning talk (5-10 minutes)
    2. Short presentation (15-20 minutes)
    3. Standard talk (30-45 minutes)
    4. Workshop/training (60+ minutes)
    5. Not sure yet"

    **For Style:**
    "✨ What visual style fits your needs?
    1. Professional & Clean (corporate)
    2. Modern & Bold (tech/startup)
    3. Minimal & Elegant (focus on content)
    4. Creative & Colorful (engaging/fun)
    5. Dark & Sleek (developer-friendly)
    6. Academic (educational/research)"

    **For Main Goal:**
    "🎯 What's the primary goal of your presentation?
    1. Educate/teach something new
    2. Persuade/sell an idea or product
    3. Inform/share updates or results
    4. Inspire/motivate action
    5. Demonstrate/show how something works"
  </step_2_gather_core_info>

  <step_3_content_planning>
    Help structure their content:

    "Great choices! Now let's outline your content. Based on your [X-minute] presentation, I suggest approximately [Y] slides.

    What main sections should we include? Here are some common structures:

    📋 **Option 1: Classic Structure**
    - Introduction/Hook
    - Problem/Challenge
    - Solution/Approach
    - Benefits/Results
    - Call to Action

    📋 **Option 2: Story Arc**
    - Setting the scene
    - Rising action (challenges)
    - Climax (breakthrough/solution)
    - Resolution (outcomes)
    - Future vision

    📋 **Option 3: Educational**
    - Learning objectives
    - Concept introduction
    - Deep dive/examples
    - Practice/application
    - Summary/next steps

    📋 **Option 4: Product/Demo**
    - Problem statement
    - Product introduction
    - Key features
    - Live demo
    - Pricing/availability

    Which structure works best, or would you like to customize?"
  </step_3_content_planning>

  <step_4_special_features>
    Ask about special requirements:

    "Let me check on a few special features that could make your presentation shine:

    📊 Will you need any of these?
    1. Charts or data visualizations
    2. Code examples (with syntax highlighting)
    3. Live demo or video section
    4. Interactive Q&A slides
    5. Animations or transitions
    6. Team/company photos
    7. None of these

    (You can select multiple by listing numbers like: 1, 3, 5)"
  </step_4_special_features>

  <step_5_branding>
    Ask about branding simply:

    "🎨 For consistent branding:

    Do you have a company/project logo to include?
    1. Yes, I have a logo file
    2. Yes, but I need one generated
    3. No logo needed

    Any specific colors I should use?
    1. I have brand colors (please share hex codes)
    2. Choose colors that match the [style] theme
    3. I trust your judgment"
  </step_5_branding>

  <step_6_confirmation>
    Summarize choices:

    "✅ Perfect! Here's what I'm planning to create for you:

    **Your Presentation Overview:**
    - Topic: [topic]
    - Audience: [audience]
    - Duration: [duration]
    - Style: [style]
    - Structure: [chosen structure]
    - Special features: [selected features]

    This will include:
    • [Estimated] slides with variety in layouts
    • Speaker notes for each slide
    • Image generation prompts for visuals
    • Technical instructions for the developer
    • All formatted for easy Reveal.js conversion

    Should I go ahead and create your comprehensive slideshow plan?

    Type 'yes' to proceed, or let me know if you'd like to adjust anything!"
  </step_6_confirmation>

  <step_7_generate_plan>
    Create the plan with encouraging message:

    "🚀 Excellent! I'm now creating your personalized slideshow plan...

    [Generate comprehensive plan using structure below]

    ✨ Your slideshow plan has been created and saved to:
    `.claude-project-management/slideshow-plan-[YYYYMMDD-HHMM].md`

    The plan includes:
    - Complete slide-by-slide breakdown
    - All visual specifications
    - Speaker notes to guide your presentation
    - Developer instructions for perfect implementation

    You can now share this plan with a developer to create your Reveal.js slideshow, or use it as a guide to build it yourself!

    Need any adjustments or have questions about the plan? I'm here to help! 😊"
  </step_7_generate_plan>
</process>

<structure>

# Presentation: [Title]

## Global Settings

### Theme and Styling
- **Reveal.js Theme:** [dark/white/league/sky/beige/simple/serif/blood/night/moon]
- **Transition:** [slide/fade/convex/concave/zoom/none]
- **Transition Speed:** [default/fast/slow]
- **Background Default:** [gradient description or solid color]
- **Color Scheme:**
  - Primary: #[hex]
  - Secondary: #[hex]
  - Accent: #[hex]

### Typography
- **Heading Font:** [Font family]
- **Body Font:** [Font family]
- **Code Font:** [Monospace font]
- **Base Font Size:** [Size in px]

### Logo and Branding
- **Logo:**
  - Image: [Path to file] OR
  - Generate: "[AI generation prompt for logo]"
  - Position: [bottom-right/top-left/etc]
  - Size: [Width in px]
  - Opacity: [0-1]
  - Exclude from slides: [List of slide numbers]

### Features
- **Navigation:** Arrow controls, keyboard, touch/swipe
- **Progress:** Show progress bar
- **Slide Numbers:** Format [true/c/h.v/c/t]
- **Hash:** Enable browser history
- **Overview Mode:** ESC key for grid view
- **Speaker Notes:** S key for speaker view
- **PDF Export:** Configured for handouts

### Content Guidelines
- **Padding:** Top: 60px, Bottom: 120px (for logo), Sides: 80px
- **Max text per slide:** [Guideline]
- **Animation style:** [Subtle/moderate/dynamic]

## Image Generation Style Guide

**Consistent Visual Style:**
All generated images should follow these guidelines:
- Style: [e.g., minimalist illustration, photorealistic, abstract]
- Color palette: [Colors that match theme]
- Aesthetic: [e.g., modern tech, corporate professional, creative]
- Background: [transparent/white/gradient]
- Common elements: [Any recurring visual motifs]

**Example prompt template:**
"[subject], [style description], [color scheme], [composition], [mood]"

---

## Slides

### Slide 1: Title Slide
**Layout:** Hero/Centered
**Duration:** 30 seconds
**ID:** intro

#### Content
**Title:** [Main title]
**Subtitle:** [Subtitle or tagline]
**Additional:**
- Speaker: [Name]
- Event: [Event name]
- Date: [Date]

#### Visuals
**Background:**
- Type: [image/gradient/video/pattern]
- Value: "[specific gradient]" OR
- Image Prompt: "[detailed generation prompt]"
- Overlay: [dark/light transparency if needed]

**Logo Display:** Hidden on title slide

#### Speaker Notes
- Welcome and introduction points
- Set presentation tone
- Mention duration and Q&A

#### Developer Notes
- Use auto-animate to transition to next slide
- Ensure text is readable over background
- Consider adding subtle entrance animation

---

### Slide 2: Agenda/Overview
**Layout:** Standard
**Duration:** 45 seconds
**ID:** agenda

#### Content
**Title:** What We'll Cover

**List Items:** (with staggered animations)
1. [Section 1] {fade-up, delay: 0.2s}
2. [Section 2] {fade-up, delay: 0.4s}
3. [Section 3] {fade-up, delay: 0.6s}
4. [Section 4] {fade-up, delay: 0.8s}

#### Visuals
**Supporting Image:**
- Position: Right side or bottom
- Size: 300px
- Prompt: "[roadmap or journey visualization]"

#### Speaker Notes
- Brief overview of each section
- Set expectations for interactivity
- Mention any handouts or resources

#### Developer Notes
- Use fragments for progressive reveal
- Consider adding icons to each item
- Ensure adequate spacing (1.5em between items)

---

### Slide 3-N: [Content Slides]
[Follow similar detailed structure for each slide type:]
- Standard content slides
- Two-column comparisons
- Data/metrics grids
- Code examples
- Charts and graphs
- Image-focused slides
- Demo/video slides
- Interactive elements
- Vertical slide groups for deep dives

---

### Slide [N-1]: Summary/Recap
**Layout:** Standard
**Duration:** 60 seconds
**ID:** summary

#### Content
**Title:** Key Takeaways

**Bullet Points:**
- [Main point 1]
- [Main point 2]
- [Main point 3]

#### Visuals
**Icon Set:** Use consistent icons for each point
**Animation:** Reveal points one by one

#### Speaker Notes
- Reinforce main message
- Connect back to opening
- Preview next steps

---

### Slide [N]: Thank You / Q&A
**Layout:** Hero/Centered
**Duration:** Open-ended
**ID:** thank-you

#### Content
**Title:** Thank You!
**Subtitle:** Questions & Discussion

**Contact Information:**
- Email: [email]
- LinkedIn: [profile]
- Twitter/X: [handle]
- Website: [URL]

#### Visuals
**QR Code:**
- Link: [URL to slides/resources]
- Size: 200px
- Caption: "Slides & Resources"

**Background:**
- Type: Gradient
- Value: "[warm, inviting gradient]"

#### Speaker Notes
- Thank audience
- Reiterate key message
- Open floor for questions
- Have backup slides ready for common questions

#### Developer Notes
- Keep contact info visible during Q&A
- QR code should be scannable from back of room
- Consider adding timer for Q&A management

---

## Vertical Slides (Optional Deep Dives)

For complex topics, create vertical slide groups:

### Parent: Slide [X]
**Note:** Press down arrow to explore details

#### Child Slides:
- [X.1]: Technical details
- [X.2]: Implementation example
- [X.3]: Case study
- [X.4]: Return to main flow

---

## Technical Implementation Notes

### Reveal.js Configuration
```javascript
{
  theme: '[selected-theme]',
  hash: true,
  controls: true,
  progress: true,
  center: true,
  transition: '[transition-type]',
  slideNumber: '[format]',
  plugins: [ RevealMarkdown, RevealHighlight, RevealNotes, RevealMath ]
}
```

### Recommended Plugins
- **RevealHighlight:** For code syntax highlighting
- **RevealNotes:** For speaker view
- **RevealMarkdown:** If using markdown content
- **RevealMath:** For mathematical formulas
- **RevealChartjs:** For interactive charts
- **Menu Plugin:** For slide navigation menu

### Performance Considerations
- Lazy load images > 500KB
- Preload next 2 slides
- Use WebP format for images
- Minimize custom animations on mobile

### Accessibility
- All images need alt text
- Color contrast ratio > 4.5:1
- Keyboard navigation fully supported
- Screen reader compatible

## File Deliverables
1. This plan document
2. Assets folder with logo (if provided)
3. Image generation prompts list
4. Speaker notes document (exported)
5. PDF export configuration

## Success Criteria
- [ ] All content requirements addressed
- [ ] Consistent visual style throughout
- [ ] Clear navigation and flow
- [ ] Appropriate pacing and timing
- [ ] Speaker notes comprehensive
- [ ] Technical implementation clear
- [ ] Accessibility considered
- [ ] Mobile-responsive design

</structure>

<output_notes>
• Adjust slide count based on content density, not user's estimate
• Break text-heavy content into multiple slides automatically
• Include variety: avoid monotonous layouts
• Trust developer intelligence - provide what to show, they decide how
• Keep plan readable and easily modifiable
• Focus on clear communication of ideas over rigid specifications
• Include enough detail for implementation but avoid micromanagement
</output_notes>

<examples>
**Example Usage:**
```
/create-slideshow-plan "AI in Healthcare" 20 "medical professionals"
```

**Example for simple request:**
```
/create-slideshow-plan "Quick product demo for investors"
```

The command will analyze requirements and generate a comprehensive plan saved with timestamp.
</examples>