# Southtown Community Arts | Module 12 WordPress Handoff

## Project links
- Published WordPress homepage: 
- Module 11 design baseline: [ADD DIRECT GITHUB COMMIT URL]

## Implementation decisions
My goal for this build is to keep the site close to my Module 11 design and make it easy for visitors to find programs and news. I plan to use editable WordPress blocks so staff can update the site without changing code.

- Global styles: [Record the actual colors, heading/body fonts, button style and content width from your Module 11 design.] (See Evidence)
- Shared structure: Home, Programs, News and About, in that order. The plan is to use a shared header and footer across the site, with the approved contact information in the footer.
- Branded pattern: Southtown Callout. Use an unsynced pattern so Programs and About can have different approved text and buttons. Programs links to News and About links to Programs. [Add actual page links after publishing.]

### Controlled development change
Proposed change: keep keyboard focus easy to see on the branded callout links. Add the class `southtown-callout` to the outer Group block of both callouts. Add this CSS in the Site Editor's Additional CSS area if supported by the approved theme.

```css
.southtown-callout a:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 4px;
}
```

This gives keyboard users a clearer indication of which callout link is selected. The class limits the change to the callout instead of changing every link on the site. The editor's normal button controls do not generally provide a separate focus-visible setting.

Reference: https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible

Test: [After applying the CSS, use Tab to reach both callout links. Record whether the outline is visible, has enough contrast and is not clipped.]

## One visible design revision
- Before: [Describe an actual issue in your original comp or first WordPress build.]
- Change: [Describe what you changed, such as spacing between program cards or mobile image cropping.]
- Result: [Identify the published page and section where the improvement can be seen.]

## Visitor and editor QA
Use 1440px and 390px as suggested test widths. Record actual results below; these tests are not completed yet.

| Check | Result |
| --- | --- |
| Home → Programs → News → announcement | Pending |
| About callout → Programs | Pending |
| Shared navigation and footer on all pages | Pending |
| Home at 1440px and 390px: layout, cropping, overflow | Pending |
| Programs at 1440px and 390px: layout, cropping, overflow | Pending |
| Heading order and meaningful image alt text | Pending |
| Text and button contrast | Pending |
| Keyboard menu operation at narrow width and visible focus | Pending |
| Published client update at both widths | Pending |
| Navigation, footer and callout after client update | Pending |

### Client update
The requested update is to replace the opening sentence under Community Workshops in the Programs Page editor after styling the site:

> Short-format workshops introduce participants to a focused medium or technique through guided, beginner-friendly practice.

[Record the actual published result and post-update checks here.]

## Images and AI use
- Image credits: [Link to Module 11 image credits. List any changed images and their sources.]
- AI assistance: I used "Cursor Chatbox" and "Relume A.I." to help organize the handoff, draft the build instructions and suggest a scoped CSS rule and Github Push/Commit Descriptions
## Evidence
### Home at a wide viewport
![Published Southtown Home page at a wide viewport](evidence/home-customized.png)

### Programs at a wide viewport
![Published Southtown Programs page at a wide viewport](evidence/programs-customized.png)

### Branded pattern in the editor
![Named Southtown Callout pattern in the WordPress editor](evidence/branded-pattern.png)

### Home at a narrow viewport
![Published Southtown Home page at a narrow viewport](evidence/mobile-customized.png)

### Client update in the editor
![Updated Community Workshops sentence in the Programs Page editor](evidence/editor-maintainability.png)
