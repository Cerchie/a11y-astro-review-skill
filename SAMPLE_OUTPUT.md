_The review for my personal site follows_:

 Accessibility Review                                                                                          
                                                                                                                
  🔴 Critical                                                                                                   
                                                                                                              
  1. Homepage has no — index.astro:31
  The featured article uses < \h2 id="featured-heading"> as the first heading on the page. There's no <\h1>
  anywhere. Screen reader users who navigate by headings land in the middle of an outline with no page-level
  heading to orient them.

  Fix: add an <\h1> above the article (it can be visually hidden if you don't want it visible):
  <\h1 class="sr-only">Lucia Cerchie — Writing</\h1>
  And add this to your CSS:
  ```
  .sr-only {
    position: absolute; width: 1px; height: 1px;
    padding: 0; margin: -1px; overflow: hidden;
    clip: rect(0,0,0,0); white-space: nowrap; border: 0;
  }
```

  2. back-link has no focus style — style.css:429
  The .back-link only has a hover state; there's no :focus-visible rule. Keyboard users won't see any indicator
  when it's focused.

  Fix:
  .back-link:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; }

  3. nav a:focus-visible removes outline before restoring it — style.css:102
  Line 102 sets outline: none on nav a:hover, nav a:focus-visible, then line 103 immediately re-adds it for
  :focus-visible only. The combined rule on line 102 means hover also removes the outline, but more importantly
  it's fragile — if specificity ever shifts, focus could lose its style silently.

  Fix: separate the hover and focus rules:
  nav a:hover { color: var(--accent); }
  nav a:focus-visible { color: var(--accent); outline: 2px solid var(--accent); outline-offset: 3px; }

  ---
  🟡 Important

  4. Homepage title is just "Lucia Cerchie" — index.astro:15
  Every page should have a descriptive, unique <title>. The homepage title doesn't describe what the page is
  about and is identical to the author name used everywhere.

  Fix:
  <Base title="Lucia Cerchie — Writing & Essays">

  5. Hero image on homepage conflicts with aria-hidden — index.astro:21–25
  The <div> wrapping the hero has role="img" and aria-label="Decorative header image for featured essay", but
  the inner <img> also has aria-hidden="true". The role="img" on the div signals the image is meaningful (and
  gives it an accessible name), but then marks it decorative via aria-hidden on the child. Pick one: either it's
   decorative (both elements get aria-hidden) or it's meaningful (the div gets a real description and the img
  loses aria-hidden). Since hero images here are decorative, simplify:
  <div class="article-hero" aria-hidden="true">
    <img src={...} alt="" />
  </div>

  6. watercolor-thumb buttons are <\div> elements with no role — style.css:335
  The CSS class .watercolor-thumb with cursor: pointer suggests these are interactive, but if they're <div>
  elements they have no button role and aren't keyboard reachable. (I can't confirm without seeing the
  component, but flagging it.)

  7. footer a:focus-visible is missing — style.css:485
  Footer links have hover styles but no explicit focus style. The global :focus-visible rule at line 505 should
  catch this, but it's worth confirming the footer links aren't inside something that overrides it.

  8. contact-list a links have no focus style — style.css:467
  Same as above — hover only, relying on the global rule. Explicit is safer.

  9. Color contrast: --slate on --paper needs checking
  --slate: #4a5070 on --paper: #f6f1e7 — this is used for bylines, meta text, and the back link. At small mono
  sizes (.68rem, .65rem) this combination likely falls below 4.5:1. Worth running through a contrast checker;
  you may need to darken --slate slightly or increase font size.

  10. --faint text is almost certainly failing contrast
  --faint: #b8c0d8 is used as a text color in .watercolor-info, .watercolor-spinner, .about-portrait. This is a
  very light blue-grey on the cream background — almost certainly below 3:1. Consider using --slate instead for
  any actual text.

  ---
  🟢 Enhancements

  11. No prefers-reduced-motion guard on transitions
  There are several transition: rules (nav color, read-more, back-link, watercolor opacity). Users with
  vestibular disorders who set prefers-reduced-motion: reduce will still see them. Add to the CSS:
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { transition: none !important; animation: none !important; }
  }

  12. MDX images in articles lack alt text guidance
  The article content (e.g. tiny-toilets.mdx) includes ![alt text](image.jpg) — make sure every image in MDX has
   descriptive alt text, not placeholder text. The two diagram images in the tiny toilets article
  (circleline.png, circleradius.png) have alt text but it reads as a description of the visual — good, though
  you could make it slightly more descriptive of the meaning (e.g. "A circle and a separate line with no
  relationship shown" vs "A circle with a line drawn from its center to its edge, illustrating radius").

  13. Writing nav link goes to /#main-article, not /
  This is fine functionally, but if a screen reader user is on the homepage and activates "Writing", the
  fragment link scrolls them but doesn't update aria-current. Consider whether this link needs aria-current
  logic too.
