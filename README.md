![Web, media and automation](assets/spectrum.svg)

**Web interfaces** · Responsive layouts and right-to-left navigation with React, TypeScript and JavaScript. Input ranges from a touchscreen to a four-way TV remote.

**Audio & video** · Live HLS streaming, quality selection and local recording. In the browser, multitrack audio with shared playback controls and independent muting.

**Automation** · Node.js bots for messaging and approval workflows. Python scripts that turn web pages and XML feeds into structured data.

**Testing & delivery** · C# unit tests with MSTest and NUnit, browser tests with Playwright and Windows builds verified by GitHub Actions.

<details>
<summary><strong>Engineering details and tools</strong></summary>

### How fast does navigation feel?

A new stream can take seconds to load. The first keypress should still move the selection immediately. Keeping the controls in place as titles change makes repeated channel switches predictable. Playwright can measure the delay between a keypress and a visible focus change.

### When should playback switch sources?

Start with the highest available resolution. Give a brief stall time to recover before falling back to another source. If the viewer changes channels again, cancel outstanding requests so the previous stream stops competing for bandwidth.

### What gets tested?

- **Business rules** · Run the same scenarios in MSTest and NUnit to check who can cancel a reservation and who should be denied.
- **Browser behavior** · Check keyboard navigation, focus movement and layouts at different screen sizes.
- **Release builds** · Validate the data, package the Windows executable with PowerShell and run a startup check on the finished build.

### More of the toolkit

- **UI** · HTML, CSS, Tailwind CSS and progressive web apps
- **Services** · Express, Flask and local development with Docker
- **Platforms** · Windows, web apps on iOS and iPadOS, Samsung Tizen
- **Core programming** · Object-oriented design in Java and C#, linked lists, queues, stacks and binary trees

</details>
