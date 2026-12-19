I need you to build my personal developer portfolio as one single index.html file. Everything (HTML, CSS, SVG, JS) goes in that one file. No React, no Tailwind, no npm, no build step, no backend. I should be able to just double-click it and it opens in the browser. Please don't create any other files or a README, I only want index.html.

I really don't want it to look like one of those generic AI portfolio templates. The vibe I'm going for is deep emerald green, liquid marble flowing in the background, small touches of antique gold, dark glassy surfaces and nice typography. Dark theme by default, but I also want a proper light theme (soft sage and warm ivory, still with the emerald and gold, not just the dark one inverted) and it should pick up the system theme automatically. Put all the colours in CSS variables. These are the dark colours I want: background #071812, secondary background #0b2119, card rgba(9,31,23,0.82), secondary card rgba(12,39,29,0.92), text #f2f1e9, muted text #a7b8ad, emerald #55d69a, light emerald #a1f1c7, gold #d5bd87, deep river green #063a2b, river green #08744e, glass green #28a879, river gold #a7834d, light river gold #dec99a. Use Quantico from Google Fonts for my name and the quote, and a normal system font for everything else. Add fallbacks in case Google Fonts doesn't load.

The background is a big part of this, so please don't skip it or make it static. I want a full-screen inline SVG of liquid marble: a bunch of emerald and gold ribbons made with paths, gradients, transparency and lots of blur. Split it into three groups and animate each one separately with CSS (different speeds, directions, delays, movement, rotation and scale) so it slowly flows on its own even if I don't touch the mouse. Double-check the animations are actually working on the SVG groups, because I've had that silently fail before. It should sit behind everything, cover the whole screen and never block clicks. Also add a light grain/noise texture over the page, and on desktop a soft emerald/gold glow that follows the cursor smoothly (use requestAnimationFrame so it lags a bit instead of snapping). Turn the glow off on touch devices and for people with reduced motion on.

In the middle of the page there's a profile card, max around 820px wide, responsive, with lots of padding and about 22px rounded corners. Dark see-through emerald background, a thin gradient antique-gold border that looks like a subtle metal detail (not bright yellow), a very soft gold glow and a nice deep shadow. Most important thing here: the text has to stay completely sharp. No floating animation, no scaling, no heavy backdrop blur on the card. Once it shows up it should just stay put in the centre.

Here's what goes in the card, in this order, and please keep the text exactly as written:

At the top, a small uppercase line "Independent mind · 2026", and on the right a little pulsing green dot with "Available for select work".

Then a round monogram with "VS" in it (dark emerald fill, thin emerald border, slight inner glow, gold serif letters). Next to it my name "Vaibhav Sharma" in Quantico bold, emerald, around 38px on desktop. Under that "Programmer / Researcher / Software Developer" in small muted gold, and then a small location pin icon (inline SVG) with "Raipur, Chhattisgarh, India" in a muted colour.

Then my quote, in Quantico, a bit bigger than the body text, with a thin gold line on its left: “I don't just write code. I think about how things work, why they work, and how they can work better.”

Then a small gold "About me" heading in Quantico and this paragraph in muted text: Currently pursuing M.Tech in Computer Science and Engineering at NIT Raipur. I research deep learning and systems security, freelance in full-stack software, and explore practical applications for intelligent systems. I enjoy unpacking complex problems, questioning assumptions, and finding more efficient solutions through critical thinking and research-driven engineering.

Then my skills in a two-column grid (left column a little narrower). Each group gets a small uppercase gold label and small rectangular tags with a thin border, transparent background and slightly rounded corners. On hover the border should go gold and the text gets a hint of emerald. Keep the tags compact, I don't want big pills. The groups are: Core languages: C++, Rust, Python, TypeScript. Systems & networking: Linux / Unix, Bash scripting, TCP/IP, gRPC, REST APIs, Distributed Systems, Architecture, High Performance Computing. Cloud & engineering: Docker, Kubernetes, AWS, CI/CD, Unit Testing, Integration Testing. Databases: PostgreSQL, SQLite, Relational Data Modelling.

Under that, a highlighted box titled "Beyond the Tech Stack" with a faint gold background, a thin gold border on the left and rounded right corners. Inside, these items wrapping in a row with little gold dots between them: Critical Thinking, Problem Solving, System Design, Algorithmic Reasoning, Research Driven Engineering.

Then a subtle divider and the contact part: "Start a conversation", my email vaibhavsharmanaila765@gmail.com as a mailto link, and two buttons next to it: "Copy email" (copies the email using the Clipboard API, with a fallback, and shows a small toast) and "⌘ Terminal" (opens the terminal I describe below).

At the bottom, "GitHub ↗" linking to https://github.com/veirz6433/ and "LinkedIn ↗" linking to https://www.linkedin.com/in/vaibhav-sharma-2106891b1/, both opening in a new tab with rel="noopener noreferrer". On the right of that row, "PROFILE / 001" in small gold monospace.

Theme switcher: a small rounded button in the top-right corner showing the current theme and a little arrow. Clicking it opens System, Light and Dark. System follows the OS (including if the OS changes while the page is open), Light and Dark force that theme. Save the choice in localStorage under "vs-theme" and apply it with a small script in the head so the page doesn't flash the wrong theme on load. The menu should close on outside click or Escape, and please set aria-expanded on the button and aria-checked on the options.

Intro animation when the page loads: I want a liquid emerald and gold reveal. It starts as a thin glowing vertical slash in the middle, stretches into a horizontal line, then spreads into a big organic liquid blob that covers the screen for a moment and fades out. Do it with CSS keyframes, gradients, changing border-radius, opacity and a bit of glow. Show the text "A considered digital identity" while it plays, and a "Skip intro ↗" button in the bottom right that ends it immediately. It should finish on its own after about 2.35 seconds and the card should fade in smoothly (again, no floating or blurry text). If someone has reduced motion turned on, skip the intro completely.

The terminal should look like a real minimal desktop terminal, not a regular popup. Almost black green background, thin muted green border, rounded corners, soft shadow, about 600x540 on desktop and resized to fit on phones. Title bar with red, gold and green dots, the title "~/profile | vaibhav" and a close button on the right. Monospace text in a muted green-grey, with a gold prompt "vaibhav@profile:~$". The input should be focused as soon as it opens. Start with "Welcome. Type help to see available commands." Commands are typed in a real input and run on Enter, each one shows up in the history with the prompt, and it scrolls down automatically. The commands and replies are:

help: Available commands: help, about, skills, location, contact, clear

about: Vaibhav Sharma, Programmer and Researcher pursuing M.Tech CSE at NIT Raipur.

skills: C++ / Rust / Python / TypeScript; Linux, networking, cloud engineering and databases.

location: Raipur, Chhattisgarh, India

contact: vaibhavsharmanaila765@gmail.com

clear: clears the output

Anything else: Command not found. Try “help” to see what is available.

Use textContent for all terminal output so nothing gets injected as HTML. It should close with the close button, clicking outside it or Escape, and then focus should go back to the Terminal button.

For mobile, under about 560px: less padding on the card, smaller monogram and text, skills in one column, contact buttons on their own row, terminal fits on screen, social links still readable and no sideways scrolling. On really narrow phones shrink things a bit more but don't let anything break.

Also please: use semantic HTML, proper labels and ARIA, visible focus outlines for keyboard users, good contrast in both themes, and hide all the decorative background stuff from screen readers. Handle reduced motion separately for the intro and for the background. Use CSS animations wherever you can and only use requestAnimationFrame for the cursor glow. No libraries, no external images, avoid layout shifts, and don't put heavy blur on anything with text. Every button has to actually do something. Don't add any sections, projects, stats or contact info I didn't mention.

I care way more about it looking great and everything working than about the code being short, so please do the full thing and not a rough version. When you're done, go through the whole file and check for bugs: every ID the JS uses exists, all the event listeners are hooked up, and the theme switcher, terminal, copy button and mobile layout all work.

![alt text](image.png)