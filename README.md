<p align="right">
  <a href="https://github.com/BENJAMIN-1-WS/BENJAMIN-1-WS/blob/main/README.he.md#hebrew"><img src="assets/hebrew.svg" alt="עברית" width="100" height="34"></a>
</p>

<picture>
  <source media="(max-width: 575px)" srcset="assets/profile-mobile.svg">
  <img src="assets/profile.svg" width="100%" alt="Terminal showing my work in web development, media, automation and testing. A text version follows.">
</picture>

<details>
<summary><strong>Read as plain text</strong></summary>

**Full-stack development** · I build React apps in TypeScript with backend services in Node.js and Python. My interfaces support Hebrew (RTL), touchscreens, keyboards and TV remotes.

**Video & audio** · My HLS players adjust video quality and recover from stream interruptions. Audio tracks stay in sync, with separate controls for each track.

**Automation & data processing** · I build bots to manage requests and approvals. I also collect data from websites and process JSON and XML.

**Testing & releases** · I use MSTest and NUnit for C# unit tests, Playwright for browser tests and GitHub Actions to verify Windows releases.

</details>

<details>
<summary><strong>Engineering notes &amp; tools</strong></summary>

### Navigating with a TV remote

The focus indicator moves as soon as the viewer presses a button, even while a stream is loading. The channel arrows stay in place when the title changes. A Playwright test measures the time between a key press and the next card receiving focus.

### Recovering from a stalled stream

The player prefers the highest available resolution. It gives a brief stall time to clear before switching to a backup source. When the viewer changes channels, it cancels pending requests for the previous stream.

### Working with AI

I use AI to review code, compare approaches and draft tests. For a slow interface, I look for unnecessary work in the input handler and measure the response time before and after each change.

### Testing a release

- **Business rules** · Verify that only an administrator or the customer who placed an order can cancel it.
- **Interface** · Check keyboard and remote navigation, right-to-left layouts and touch targets.
- **Windows** · Validate the data, package the app with PowerShell and confirm that the executable launches.

### Languages & tools

- **Frontend** · JavaScript, TypeScript, React, HTML, CSS, Tailwind CSS
- **Backend** · Node.js, Express, Python, Flask, Docker
- **Computer science** · Object-oriented programming in Java and C#, linked lists, queues, stacks and binary trees
- **Platforms** · Windows, iOS and iPadOS web apps, Samsung Tizen TV

</details>
