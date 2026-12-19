---
layout: single-file-deck.html
title: Semantic Component Testing
description: An alternative to visual regression that puts Usability first
coverImage: /decks/semantic-component-testing/images/cover.png
date: 2024-08-22
published: true
venue:
  name: Red Hat
icons:
  - rel: shortcut icon
    sizes: any
    href: /decks/semantic-component-testing/images/red-hat.svg
tags:
  - deck
---

# Semantic Component Testing {data-slide-tag-name=slidem-slide}

<ul class="icon-grid">
  <li><!--- keyboard --->
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 36 36"><path d="M9 24.62h1a.62.62 0 0 0 0-1.24H9a.62.62 0 0 0 0 1.24Zm5.62-.62a.61.61 0 0 0-.62-.62h-1a.62.62 0 1 0 0 1.24h1a.61.61 0 0 0 .62-.62Zm6.38.62h1a.62.62 0 0 0 0-1.24h-1a.62.62 0 0 0 0 1.24Zm-7-3h1a.62.62 0 0 0 0-1.24h-1a.62.62 0 1 0 0 1.24Zm-3-1.24H9a.62.62 0 0 0 0 1.24h2a.62.62 0 1 0 0-1.24Zm11 1.24h1a.62.62 0 0 0 0-1.24h-1a.62.62 0 0 0 0 1.24Zm-5 3h1a.62.62 0 0 0 0-1.24h-1a.62.62 0 1 0 0 1.24Zm.38-3.62a.61.61 0 0 0 .62.62h1a.62.62 0 0 0 0-1.24h-1a.61.61 0 0 0-.62.62ZM25 24.62h2a.62.62 0 0 0 0-1.24h-2a.62.62 0 0 0 0 1.24Zm2 1.76h-1a.62.62 0 0 0 0 1.24h1a.62.62 0 0 0 0-1.24Zm-16 0H9a.62.62 0 1 0 0 1.24h2a.62.62 0 1 0 0-1.24Zm15-4.76h1a.62.62 0 0 0 0-1.24h-1a.62.62 0 0 0 0 1.24Zm-3 4.76h-9a.62.62 0 0 0 0 1.24h9a.62.62 0 0 0 0-1.24Z"></path><path d="M31 16.38H18.51V15a2.63 2.63 0 0 0-2.62-2.62h-5a1.38 1.38 0 1 1 0-2.75h14a2.63 2.63 0 0 0 0-5.25h-7a.63.63 0 1 0 0 1.25h7a1.38 1.38 0 0 1 0 2.75h-14a2.63 2.63 0 1 0 0 5.25h5A1.37 1.37 0 0 1 17.26 15v1.38H5a.62.62 0 0 0-.62.62v14a.62.62 0 0 0 .62.63h26a.62.62 0 0 0 .62-.63V17a.62.62 0 0 0-.62-.62Zm-.62 14H5.62V17.63h24.76Z"></path></svg>
  </li>
  <li><!--- view --->
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 36 36"><path d="M32.52 17.65c-6.74-10.18-22.3-10.18-29 0a.64.64 0 0 0 0 .7c6.74 10.18 22.3 10.18 29 0a.64.64 0 0 0 0-.7ZM18 24.78A16.31 16.31 0 0 1 4.76 18C11.05 9 25 9 31.24 18A16.31 16.31 0 0 1 18 24.78Z"></path><path d="M18 13.38c-6.11.19-6.11 9 0 9.25 6.11-.2 6.11-9.06 0-9.25Zm0 8a3.38 3.38 0 0 1 0-6.75 3.38 3.38 0 0 1 0 6.75Z"></path></svg>
  </li>
  <li><!--- brain --->
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 36 36"><path d="M31.625 16.5a6.128 6.128 0 0 0-3.15-5.352c.1-.379.15-.763.15-1.148a4.63 4.63 0 0 0-4.6-4.625 4.136 4.136 0 0 0-3.525-2c-.916 0-1.785.297-2.5.847a4.082 4.082 0 0 0-2.5-.847 4.136 4.136 0 0 0-3.525 2A4.63 4.63 0 0 0 7.375 10c0 .385.05.77.15 1.148a6.121 6.121 0 0 0-3.111 4.777c-.003.026-.015.048-.015.075 0 .013.007.024.007.037-.011.154-.031.307-.031.463 0 1.917.886 3.694 2.394 4.852a6.038 6.038 0 0 0-.394 2.148 6.094 6.094 0 0 0 4.373 5.864A5.101 5.101 0 0 0 18 31.972a5.101 5.101 0 0 0 7.252-2.608 6.078 6.078 0 0 0 4.32-5.214c.013-.05.03-.097.03-.15 0-.023-.01-.042-.012-.064.01-.146.035-.288.035-.436 0-.738-.132-1.458-.394-2.148a6.095 6.095 0 0 0 2.394-4.852ZM11.852 28.729V26c0-.758.617-1.375 1.375-1.375a.625.625 0 0 0 0-1.25A2.628 2.628 0 0 0 10.602 26v1.985A4.847 4.847 0 0 1 7.625 23.5c0-.727.162-1.433.48-2.099a.624.624 0 0 0-.226-.796 4.854 4.854 0 0 1-2.246-3.98H8A2.378 2.378 0 0 1 10.375 19a.625.625 0 0 0 1.25 0 3.6 3.6 0 0 0-.962-2.44A3.625 3.625 0 0 0 13.65 13a.625.625 0 0 0-1.25 0 2.378 2.378 0 0 1-2.375 2.375H5.769a4.872 4.872 0 0 1 2.77-3.336.626.626 0 0 0 .329-.803A3.345 3.345 0 0 1 8.625 10 3.379 3.379 0 0 0 12 6.625c.042 0 .081.007.122.013l.158.018a.612.612 0 0 0 .618-.36 2.884 2.884 0 0 0 2.602-1.67c.699 0 1.351.26 1.875.717v4.938a2.372 2.372 0 0 1-1.75-2.28.625.625 0 0 0-1.25 0c0 1.784 1.3 3.263 3 3.56v19.317a3.849 3.849 0 0 1-1.875.497c-1.66 0-3.114-1.061-3.647-2.646Zm16.27-8.123a.624.624 0 0 0-.228.795c.3.628.456 1.292.474 1.974H27A2.378 2.378 0 0 0 24.625 21a.625.625 0 0 0-1.25 0A3.629 3.629 0 0 0 27 24.625h1.229a4.837 4.837 0 0 1-3.6 3.612.626.626 0 0 0-.453.42 3.85 3.85 0 0 1-3.676 2.718c-.662 0-1.3-.177-1.875-.497V25.72a2.372 2.372 0 0 1 1.75 2.28.625.625 0 0 0 1.25 0c0 1.784-1.3-3.263-3-3.56v-7.814H23c.823 0 1.615.3 2.232.844a.625.625 0 0 0 .827-.938 4.613 4.613 0 0 0-2.392-1.095c.59-.645.958-1.495.958-2.436a.625.625 0 0 0-1.25 0A2.378 2.378 0 0 1 21 15.375h-2.375V5.343a2.836 2.836 0 0 1 1.875-.718 2.88 2.88 0 0 1 2.547 1.572A2.38 2.38 0 0 1 21 7.375a.625.625 0 0 0 0 1.25 3.63 3.63 0 0 0 3.223-1.978c1.755.117 3.152 1.568 3.152 3.353 0 .414-.082.83-.243 1.236a.626.626 0 0 0 .33.803 4.878 4.878 0 0 0 2.913 4.46 4.858 4.858 0 0 1-2.254 4.106Z"></path></svg>
  </li>
  <li><!--- code --->
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 36 36"><path d="M31 4.38H5a.62.62 0 0 0-.62.62v26a.62.62 0 0 0 .62.62h26a.62.62 0 0 0 .62-.62V5a.62.62 0 0 0-.62-.62Zm-.62 26H5.62V5.62h24.76Z"></path><path d="M17.24 21.54a.62.62 0 0 0 .74-.49l1.24-5.84a.64.64 0 0 0-.48-.75.63.63 0 0 0-.74.54l-1.25 5.84a.64.64 0 0 0 .49.7ZM23.12 18 21 20.11a.63.63 0 1 0 .88.89l2.56-2.56a.62.62 0 0 0 0-.89L21.88 15a.63.63 0 1 0-.88.88Zm-9 3a.63.63 0 0 0 .88-.89L12.88 18 15 15.87c.59-.56-.31-1.46-.88-.88l-2.56 2.56a.62.62 0 0 0 0 .89Z"></path></svg>
  </li>
  <li><!--- wheelchair-accessible --->
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 36 36"><path d="M31 28.38h-3.5l-1.89-8.52a.62.62 0 0 0-.61-.48h-8.38v-4.76H22a.62.62 0 0 0 0-1.24h-5.38v-2.82a3.62 3.62 0 1 0-1.24 0v2.82H13.5c-12.1.49-12.1 17.75 0 18.25a9.14 9.14 0 0 0 9.12-9.13.63.63 0 0 0-1.25 0 7.88 7.88 0 0 1-7.87 7.88C3.07 30 3.07 15 13.5 14.62h1.88V20a.62.62 0 0 0 .62.62h8.5l1.89 8.52a.62.62 0 0 0 .61.48h4a.62.62 0 0 0 0-1.24ZM13.62 7a2.38 2.38 0 0 1 4.75 0 2.38 2.38 0 0 1-4.75 0Z"></path></svg>
  </li>
</ul>

<p class=subtitle>An Alternative to Visual Regression that Puts Usability First</p>

## Familiar Component Testing Approaches {data-slide-tag-name=slidem-slide}

- DOM Property Testing
- DOM Snapshots
- Visual Regression

## DOM Property Testing {data-slide-tag-name=slidem-slide}

![FireFox Developer Tools: console.assert($0.rounded === false)][domprop]

[domprop]: images/domprop.png

{data-slide-tag-name=slidem-slide}

<rh-blockquote>When I call the `open()` method, the `expanded` DOM property should be `true`.</rh-blockquote>

### DOM Property Testing PROs {data-slide-tag-name=slidem-slide}

- Easy-to-write assertions
- Focused on public state and methods

### DOM Property Testing CONs {data-slide-tag-name=slidem-slide}

- Low degree of confidence
- Can only assert one aspect at a time
- No insight into the DOM, accessibility tree, or styles

## DOM snapshots {data-slide-tag-name=slidem-slide}

![HTML diff in gnome meld app][domdiff]

[domdiff]: images/domdiff.png

{data-slide-tag-name=slidem-slide}

<rh-blockquote>When I call the `open()` method, the shadow root's HTML should match the last known-good snapshot.</rh-snapshot>

### DOM Snapshot PROs {data-slide-tag-name=slidem-slide}

- High degree of confidence
- Validates the entire DOM, holistically
- Assertions are even simpler to write

### DOM Snapshot CONs {data-slide-tag-name=slidem-slide data-slide-reveal="pre"}

- Tightly coupled to (private) DOM structure
- Manual snapshot validation
- Can only validate serializable state

```js
// setting default semantics
this.#internals.ariaLabel = "Pick a card"
```

```js
this.#comboboxElement // shadow
  .ariaActiveDescendantElement =
    this.querySelector('x-option[active]'); // light
```

Some of these issues can be resolved by normalizing the actual and expected HTML 
with pkgs like semantic-dom-diff {slot=notes}

## Visual Regression {data-slide-tag-name=slidem-slide}

![image comparison of two screenshots][imgdiff]

[imgdiff]: images/imgdiff.png

{data-slide-tag-name=slidem-slide}

<rh-blockquote>When I call the `open()` method,
               after all animation stops,
               the element should match the last known-good screenshot
               to within a 1% margin of error.</wh-blockquote>

### Visual Regression PROs {data-slide-tag-name=slidem-slide}

- Extremely high confidence
- Direct visual feedback is great for reviewers

### Visual Regression CONs {data-slide-tag-name=slidem-slide}

- No insight into DOM or AX tree
- Can be flaky esp. cross-platform
- Same maintenance issues as DOM snapshots

## Accessibility Audits {data-slide-tag-name=slidem-slide}

![lighthouse report][audit]

[audit]: images/a11yaudit.png

{data-slide-tag-name=slidem-slide}

<rh-blockquote>Does the content of the page pass all automated aXe audits?</rh-blockquote>

## Accessibility Audits - PROS {data-slide-tag-name=slidem-slide}

- Good for whole pages / apps
- Provides comprehensive reports

## Accessibility Audits - CONS {data-slide-tag-name=slidem-slide}

- Performance issues
  - Runs all tests every time
- May not have access to in-memory state
  - Potential for false positives

## The Accessibility Tree {data-slide-tag-name=slidem-slide}

![Firefox dev tools screenshot of the accessibility tree inspector][a11ytree]

[a11ytree]: images/a11ytree.png

## Accessibility Dev Tools {data-slide-tag-name=slidem-slide data-slide-class="progressive"}

<div class="progressive-reveal">
  <img alt="Firefox accessibility dev tools" src="images/a11y-devtools-firefox.png">
  <img reveal alt="Chrome accessibility dev tools" src="images/a11y-devtools-chrome.png">
  <img reveal alt="Webkit accessibility dev tools" src="images/a11y-devtools-webkit.png">
</div>

## The Accessibility Tree - Playwright {data-slide-tag-name=slidem-slide}

- Playwright provides access to the browser's AX Tree
- It's not perfect, but it provides lots of info
{slot="notes"}

```json
{
  "role": "WebArea",
  "name": "",
  "children": [{
    "role": "combobox",
    "name": "options",
    "expanded": true,
    "focused": true,
    "autocomplete": "both",
    "haspopup": "listbox"
  }, {
    "role": "button",
    "name": "options",
    "expanded": true
  }, {
    "role": "listbox",
    "name": "options",
    "orientation": "vertical",
    "children": [{
      "role": "option",
      "name": "Select an Option",
      "disabled": true
    }, {
      "role": "option",
      "name": "1"
    }, {
      "role": "option",
      "name": "2"
    }, {
      "role": "option",
      "name": "3"
    }, {
      "role": "option",
      "name": "4"
    }, {
      "role": "option",
      "name": "5"
    }, {
      "role": "option",
      "name": "6"
    }, {
      "role": "option",
      "name": "7"
    }, {
      "role": "option",
      "name": "8"
    }, {
      "role": "option",
      "name": "9"
    }, {
      "role": "option",
      "name": "10"
    }]
  }]
}
```

## Semantic Assertions {data-slide-tag-name=slidem-slide}

Instead of asserting on the state of the DOM,
or on the state of the visual renderer,
assert on the state of the accessibility tree
{slot=notes}

```diff-json
 {
   "role": "combobox",
   "name": "options",
-  "expanded": false,
+  "expanded": true,
   "focused": true,
   "autocomplete": "both",
   "haspopup": "listbox"
 }
```

{data-slide-tag-name=slidem-slide}

<rh-blockquote>When I click the combobox toggle, assistive technology should have access to the listbox</rh-blockquote>

## Semantic Assertions - Snapshots {data-slide-tag-name=slidem-slide data-slide-reveal="mark"}

Same issues as other kinds of snapshot testing
{slot=notes}

```js/3-10
describe('clicking the first button', function() {
  beforeEach(clickButton1);
  it('remains closed', async function() {
    expect(await a11ySnapshot()).to.deep.equal({
      name: '',
      role: 'WebArea',
      children: [
        { role: 'button', name: 'Toggle 1', focused: true },
        { role: 'button', name: 'Toggle 2' },
      ],
    });
  });
});
```

## Semantic Assertions - Mocha / Chai {data-slide-tag-name=slidem-slide data-slide-reveal="mark"}

```js/3-4,7-9
describe('click combobox button', function() {
  beforeEach(() => clickElementAtCenter(element));
  it('expands the listbox', async function() {
    expect(await a11ySnapshot())
      .to.axContainRole('listbox');
  });
  it('focuses on the first item', async function() {
    expect(await a11ySnapshot())
      .axTreeFocusedNode
      .to.have.axName('1');
  });
});
```

## Semantic Assertions - PROS {data-slide-tag-name=slidem-slide data-slide-reveal="img"}

- Puts usability first
- The curb cut effect

<img alt="curb cuts"
     src="images/curb.jpeg"
     style="position: absolute;
            inset: 0;
            object-fit: fill;
            margin-inline: auto;">

the curb cut here is that we can test for correctness **based on effects**, rather than
by asserting on the **private DOM** structure
{slot=notes}

## Semantic Assertions - CONS {data-slide-tag-name=slidem-slide}

- Playwright's AX Tree may not deliver all features
- Playwright wants to [**deprecate**][thread] 😨

![github thread about deprecating playwright features][deprecate]

[deprecate]: images/deprecate.png
[thread]: https://github.com/microsoft/playwright/issues/16159

## Tradeoffs {data-slide-tag-name=slidem-slide}

<table class="tilt-heading">
  <thead>
    <tr>
      <th></th>
                  <th class="rotate">Usability?</th>
                              <th class="rotate">Reports?</th>
                                          <th class="rotate">Components?</th>
                                                      <th class="rotate">Performant?</th>
    </tr>
  </thead>
  <tbody>
    <tr class="odd">
      <th>DOM Property Testing</th> <td>❌</td> <td>❌</td> <td>✅</td> <td>✅</td>
    </tr>
    <tr class="even">
      <th>DOM Snapshots</th>        <td>❌</td> <td>✅</td> <td>✅</td> <td>❌</td>
    </tr>
    <tr class="odd">
      <th>Visual Regression</th>    <td>❌</td> <td>✅</td> <td>✅</td> <td>❌</td>
    </tr>
    <tr class="even">
      <th>a11y Audits</th>          <td>✅</td> <td>✅</td> <td>❌</td> <td>❌</td>
    </tr>
    <tr class="odd">
      <th>Semantic Testing</th>     <td>✅</td> <td>❌</td> <td>✅</td> <td>✅</td>
    </tr>
  </tbody>
</table>

## Thanks {data-slide-tag-name=slidem-slide}

<div id="thanks-links">
  <rh-avatar name="Benny Powers"
             subtitle="Principal UX Engineer, Red Hat"
             src="/assets/images/ness.png"></rh-avatar>
  <ul>
    <li>
      <a href="https://github.com/bennypowers">
        <svg><use href="#github-icon"></use></svg>
        github.com/bennypowers
      </a>
    </li>
    <li>
      <a href="https://github.com/bennypowers">
        <svg><use href="#patternfly-icon"></use></svg>
        patternflyelements.com
      </a>
    </li>
    <li>
      <a href="http://modern-web.dev/">
        <svg><use href="#modern-web-icon"></use></svg>
        Modern Web
      </a>
    </li>
  </ul>
</div>

<script data-helmet src="../../assets/dsd.js"></script>
<link data-helmet rel="stylesheet" href="index.css">
<link data-helmet rel="stylesheet" href="../../assets/red-hat-font.css">
<link data-helmet rel="stylesheet" href="https://unpkg.com/@rhds/tokens@3.0.2/css/global.css">
<script data-helmet type="module">
  const toRemove = new Set();
  const seenMarks = new WeakSet();
  for (let highlighted of document.querySelectorAll('slidem-slide mark')) {
    if (highlighted.isConnected && !seenMarks.has(highlighted)) {
      const newMark = document.createElement('mark');
      Array.from(highlighted.attributes).forEach(attr =>
        newMark.setAttribute(attr.name, attr.value))
      const first = highlighted;
      while (highlighted?.localName === 'mark') {
        seenMarks.add(highlighted);
        newMark.innerHTML = newMark.innerHTML + '\n' + highlighted.innerHTML;
        toRemove.add(highlighted);
        highlighted = highlighted.nextElementSibling;
      }
      first.replaceWith(newMark);
      const [head=''] = newMark.innerHTML.match(/^\s+/) ?? [];
      const [tail=''] = newMark.innerHTML.match(/\s+$/) ?? [];
      newMark.before(head.replace('\n', ''));
      newMark.after(tail.replace('\n', ''));
      newMark.innerHTML = newMark.innerHTML
        .replace(head, '')
        .replace(/\s+$/, '');
      toRemove.forEach(el => el.remove());
      toRemove.clear();
      let node = newMark.nextSibling;
      while (node instanceof Text) {
        const text = node;
        node = node.nextSibling;
        text.remove();
      }
      newMark.after('\n');
    }
  }
  for (let mark of document.querySelectorAll('slidem-slide mark[step]:empty')) {
    mark.remove();
  }
  for (let slide of document.querySelectorAll('slidem-slide:has(mark[step])')) {
    slide.defineSteps(slide.querySelectorAll('mark[step]'));
  }
  import '@rhds/elements/rh-avatar/rh-avatar.js';
  // hack for block quote icon size
  import { RhBlockquote } from '@rhds/elements/rh-blockquote/rh-blockquote.js';
  const orig = RhBlockquote.prototype.updated;
  RhBlockquote.prototype.updated = function(changed) {
    orig?.call(this, changed);
    const icon = this.shadowRoot.querySelector('svg');
    icon.removeAttribute('height');
    icon.removeAttribute('weight');
    icon.style.width = '1.5em'; // let's say
  };
</script>
<svg data-helmet id="icon-sprite-sheet" width="0" height="0" aria-hidden="true">
  <defs>
    <g id="github-icon"><title>GitHub</title>
  <path d="M128.001 0C57.317 0 0 57.307 0 128.001c0 56.554 36.676 104.535 87.535 121.46 6.397 1.185 8.746-2.777 8.746-6.158 0-3.052-.12-13.135-.174-23.83-35.61 7.742-43.124-15.103-43.124-15.103-5.823-14.795-14.213-18.73-14.213-18.73-11.613-7.944.876-7.78.876-7.78 12.853.902 19.621 13.19 19.621 13.19 11.417 19.568 29.945 13.911 37.249 10.64 1.149-8.272 4.466-13.92 8.127-17.116-28.431-3.236-58.318-14.212-58.318-63.258 0-13.975 5-25.394 13.188-34.358-1.329-3.224-5.71-16.242 1.24-33.874 0 0 10.749-3.44 35.21 13.121 10.21-2.836 21.16-4.258 32.038-4.307 10.878.049 21.837 1.47 32.066 4.307 24.431-16.56 35.165-13.12 35.165-13.12 6.967 17.63 2.584 30.65 1.255 33.873 8.207 8.964 13.173 20.383 13.173 34.358 0 49.163-29.944 59.988-58.447 63.157 4.591 3.972 8.682 11.762 8.682 23.704 0 17.126-.148 30.91-.148 35.126 0 3.407 2.304 7.398 8.792 6.14C219.37 232.5 256 184.537 256 128.002 256 57.307 198.691 0 128.001 0Zm-80.06 182.34c-.282.636-1.283.827-2.194.39-.929-.417-1.45-1.284-1.15-1.922.276-.655 1.279-.838 2.205-.399.93.418 1.46 1.293 1.139 1.931Zm6.296 5.618c-.61.566-1.804.303-2.614-.591-.837-.892-.994-2.086-.375-2.66.63-.566 1.787-.301 2.626.591.838.903 1 2.088.363 2.66Zm4.32 7.188c-.785.545-2.067.034-2.86-1.104-.784-1.138-.784-2.503.017-3.05.795-.547 2.058-.055 2.861 1.075.782 1.157.782 2.522-.019 3.08Zm7.304 8.325c-.701.774-2.196.566-3.29-.49-1.119-1.032-1.43-2.496-.726-3.27.71-.776 2.213-.558 3.315.49 1.11 1.03 1.45 2.505.701 3.27Zm9.442 2.81c-.31 1.003-1.75 1.459-3.199 1.033-1.448-.439-2.395-1.613-2.103-2.626.301-1.01 1.747-1.484 3.207-1.028 1.446.436 2.396 1.602 2.095 2.622Zm10.744 1.193c.036 1.055-1.193 1.93-2.715 1.95-1.53.034-2.769-.82-2.786-1.86 0-1.065 1.202-1.932 2.733-1.958 1.522-.03 2.768.818 2.768 1.868Zm10.555-.405c.182 1.03-.875 2.088-2.387 2.37-1.485.271-2.861-.365-3.05-1.386-.184-1.056.893-2.114 2.376-2.387 1.514-.263 2.868.356 3.061 1.403Z"/></g>
    <g id="patternfly-icon"><title>PatternFly</title>
  <defs>
    <linearGradient x1="50%" y1="0%" x2="50%" y2="100%" id="linearGradient-1">
      <stop stop-color="#7DC3E8" stop-opacity="0.600169362" offset="0%"></stop>
      <stop stop-color="#007BBA" offset="100%"></stop>
    </linearGradient>
  </defs>
  <g stroke="none" stroke-width="1" fill="none" fill-rule="evenodd">
    <g transform="translate(-351.000000, -422.000000)" fill="url(#linearGradient-1)" fill-rule="nonzero">
      <g transform="translate(322.000000, 395.000000)">
        <g transform="translate(29.000000, 27.000000)">
          <g>
            <path d="M29.3047523,13.6067281 L14.8028311,0.0924998513 L14.6960566,0 L14.5601618,0.0924998513 L0.0873609707,13.6067281 L0,13.689978 L0.0679474216,13.7824778 L5.82406471,21.5709653 L5.88230536,21.6449652 L5.9793731,21.6449652 L10.2794742,20.7199667 L14.5601618,26.4364575 L14.6766431,26.5937073 L14.7931244,26.4364575 L19.0932255,20.6829668 L23.3836198,21.6079653 L23.4806876,21.6079653 L23.5389282,21.5339654 L29.3047523,13.7454779 L29.3726997,13.6529781 L29.3047523,13.6067281 Z M20.9957533,15.1699756 L21.5005056,16.2522239 L18.7826087,19.878218 L17.5789687,19.6192185 L20.9957533,15.1699756 Z M21.1607685,13.7454779 L16.0841254,2.77499554 L23.2186047,11.0999822 L21.1607685,13.7454779 Z M22.3255814,16.4002236 L22.3741153,16.3354737 L22.3741153,16.2614739 L21.5587462,14.5039767 L24.1116279,11.0999822 L24.1698686,11.0999822 L24.1019211,11.0167323 L18.9573306,5.01349194 L28.411729,13.8194778 L26.4703741,16.4002236 L23.1506572,20.8864664 L19.5494439,20.1002177 L22.3255814,16.4002236 Z M12.269363,20.2482175 L14.6669363,23.3747124 L14.7931244,23.5412122 L14.9096057,23.3747124 L17.1227503,20.2482175 L18.3166835,20.516467 L14.6960566,25.3634592 L11.0754297,20.516467 L12.269363,20.2482175 Z M12.871183,19.8227181 L14.6960566,2.88599536 L16.5015167,19.8227181 L14.7542973,22.2924642 L12.871183,19.8227181 Z M13.8418605,3.34849462 L12.1237614,18.8144698 L8.73609707,14.4207268 L13.8418605,3.34849462 Z M6.17350859,11.0999822 L13.3176946,2.77499554 L8.23134479,13.7454779 L6.17350859,11.0999822 Z M10.4347826,4.99499197 L5.29019211,10.9982323 L5.22224469,11.0999822 L5.29019211,11.183232 L7.88190091,14.5502266 L7.06653185,16.3077238 L7.06653185,16.3817237 L7.06653185,16.4464736 L9.79413549,20.1002177 L6.20262892,20.8864664 L0.970677452,13.7732279 L10.4347826,4.99499197 Z M11.8131446,19.6469684 L10.6095046,19.905968 L7.90131446,16.2522239 L8.39635996,15.1699756 L11.8131446,19.6469684 Z M15.5308392,3.34849462 L20.6463094,14.4484768 L17.2683519,18.8422197 L15.5308392,3.34849462 Z"></path>
          </g>
        </g>
      </g>
    </g>
  </g></g>
    <g id="modern-web-icon"><title>Tilted sphere with longitudinal stripes</title>
<g fill="#ff0000">
	<g>

			<linearGradient id="logo-color-SVGID_1_" gradientUnits="userSpaceOnUse" x1="163.8164" y1="-672.4328" x2="163.8164" y2="-266.5325" gradientTransform="matrix(0.866 0.5 -0.5 0.866 -168.6902 527.1097)">
			<stop offset="0" style="stop-color:#84CFF3"/>
			<stop offset="0" style="stop-color:#A9E0F9"/>
			<stop offset="0.5293" style="stop-color:#668CC1"/>
			<stop offset="1" style="stop-color:#2C559C"/>
		</linearGradient>
		<path style="fill:url(#logo-color-SVGID_1_);" d="M224.26,216.546c-56.609,98.05-110.723,172.788-120.866,166.932    s27.525-90.089,84.134-188.139S298.252,22.551,308.395,28.407S280.87,118.496,224.26,216.546z"/>
	</g>
	<g>

			<linearGradient id="logo-color-SVGID_2_" gradientUnits="userSpaceOnUse" x1="-219.7428" y1="-108.4554" x2="-219.7428" y2="214.2954" gradientTransform="matrix(0.9848 0.1736 -0.1736 0.9848 332.8062 206.2297)">
			<stop offset="0" style="stop-color:#84CFF3"/>
			<stop offset="0" style="stop-color:#A9E0F9"/>
			<stop offset="0.5293" style="stop-color:#668CC1"/>
			<stop offset="1" style="stop-color:#2C559C"/>
		</linearGradient>
		<path style="fill:url(#logo-color-SVGID_2_);" d="M168.388,67.113c0,0-56.017,42.973-75.193,229.181c-6.53,43.26-3.894,78.97,10.145,87.076    c-60.859-35.137-42.317-163.195,0.097-236.657c12.391-21.461,27.608-41.802,44.414-59.687    c6.623-7.047,13.492-13.714,20.533-19.916"/>

			<linearGradient id="logo-color-SVGID_3_" gradientUnits="userSpaceOnUse" x1="-138.856" y1="-175.1664" x2="-138.856" y2="130.3041" gradientTransform="matrix(0.9848 0.1736 -0.1736 0.9848 332.8062 206.2297)">
			<stop offset="0" style="stop-color:#84CFF3"/>
			<stop offset="0" style="stop-color:#A9E0F9"/>
			<stop offset="0.5293" style="stop-color:#668CC1"/>
			<stop offset="1" style="stop-color:#2C559C"/>
		</linearGradient>
		<path style="fill:url(#logo-color-SVGID_3_);" d="M168.388,67.113c0,0-56.017,42.973-75.193,229.181    c6.413-42.484,21.664-92.249,43.634-130.303C184.706,83.068,279.401,11.591,308.341,28.3    c-39.614-22.871-93.509-2.11-139.956,38.81"/>
	</g>
	<g>

			<linearGradient id="logo-color-SVGID_4_" gradientUnits="userSpaceOnUse" x1="-3595.6011" y1="-2655.7827" x2="-3572.4814" y2="-2228.2261" gradientTransform="matrix(-0.6428 -0.766 -0.766 0.6428 -3893.9177 -910.2711)">
			<stop offset="0" style="stop-color:#84CFF3"/>
			<stop offset="0" style="stop-color:#A9E0F9"/>
			<stop offset="1" style="stop-color:#2C559C"/>
		</linearGradient>
		<path style="fill:url(#logo-color-SVGID_4_);" d="M344.658,168.607c0,0-9.208,69.999-160.881,179.709    c-34.2,27.285-66.443,42.858-80.482,34.752c60.859,35.137,162.489-44.95,204.903-118.413    c12.391-21.461,22.398-44.81,29.483-68.307c2.792-9.259,5.13-18.541,6.982-27.74"/>

			<linearGradient id="logo-color-SVGID_5_" gradientUnits="userSpaceOnUse" x1="-3469.5286" y1="-2641.7751" x2="-3678.5356" y2="-2011.9231" gradientTransform="matrix(-0.6428 -0.766 -0.766 0.6428 -3893.9177 -910.2711)">
			<stop offset="0" style="stop-color:#84CFF3"/>
			<stop offset="0" style="stop-color:#A9E0F9"/>
			<stop offset="0.5293" style="stop-color:#668CC1"/>
			<stop offset="1" style="stop-color:#2C559C"/>
		</linearGradient>
		<path style="fill:url(#logo-color-SVGID_5_);" d="M344.658,168.607c0,0-9.208,69.999-160.881,179.709    c33.586-26.795,69.058-64.886,91.028-102.94c47.876-82.924,62.429-200.67,33.489-217.378    c39.614,22.871,48.582,79.926,36.368,140.61"/>
	</g>
	<g>

			<linearGradient id="logo-color-SVGID_6_" gradientUnits="userSpaceOnUse" x1="61.3711" y1="-586.1053" x2="61.3711" y2="-260.8823" gradientTransform="matrix(0.866 0.5 -0.5 0.866 -168.6902 527.1097)">
			<stop offset="0" style="stop-color:#84CFF3"/>
			<stop offset="0" style="stop-color:#A9E0F9"/>
			<stop offset="0.5293" style="stop-color:#668CC1"/>
			<stop offset="1" style="stop-color:#2C559C"/>
		</linearGradient>
		<path style="fill:url(#logo-color-SVGID_6_);" d="M27.152,230.307C13.031,109.538,122.464,18.433,122.464,18.433l-0.001-0.002    c-1.687,0.753-3.365,1.529-5.033,2.328C81.438,38,50.093,65.908,28.632,103.079c-56.609,98.05-23.015,223.426,75.035,280.035    c-54.798-31.638-80.137-89.541-76.52-152.808"/>

			<linearGradient id="logo-color-SVGID_7_" gradientUnits="userSpaceOnUse" x1="72.6895" y1="-670.8823" x2="72.6895" y2="-354.9577" gradientTransform="matrix(0.866 0.5 -0.5 0.866 -168.6902 527.1097)">
			<stop offset="0" style="stop-color:#84CFF3"/>
			<stop offset="0" style="stop-color:#A9E0F9"/>
			<stop offset="0.5293" style="stop-color:#668CC1"/>
			<stop offset="1" style="stop-color:#2C559C"/>
		</linearGradient>
		<path style="fill:url(#logo-color-SVGID_7_);" d="M27.152,230.307C13.031,109.538,122.464,18.433,122.464,18.433l-0.001-0.002    c57.946-25.86,127.049-24.54,186.205,9.613c-85.755-49.511-191.147-4.378-247.756,93.672    c-18.961,32.841-30.044,67.454-33.177,100.827c-0.244,2.596-0.439,5.185-0.587,7.764"/>
	</g>
	<g>

			<linearGradient id="logo-color-SVGID_8_" gradientUnits="userSpaceOnUse" x1="-3053.2617" y1="-745.8848" x2="-3053.2617" y2="-206.5073" gradientTransform="matrix(-0.866 -0.5 -0.5 0.866 -2582.2083 -866.3355)">
			<stop offset="0" style="stop-color:#84CFF3"/>
			<stop offset="0" style="stop-color:#A9E0F9"/>
			<stop offset="0.5293" style="stop-color:#668CC1"/>
			<stop offset="1" style="stop-color:#2C559C"/>
		</linearGradient>
		<path style="fill:url(#logo-color-SVGID_8_);" d="M274.26,372.975C385.91,324.82,410.093,184.496,410.093,184.496l0.002,0    c0.191,1.838,0.358,3.679,0.5,5.522c3.065,39.791-5.432,80.89-26.893,118.062c-56.609,98.05-181.985,131.644-280.035,75.035    c54.798,31.638,117.614,24.63,170.595-10.136"/>

			<linearGradient id="logo-color-SVGID_9_" gradientUnits="userSpaceOnUse" x1="-3041.9434" y1="-722.2291" x2="-3041.9434" y2="-60.6206" gradientTransform="matrix(-0.866 -0.5 -0.5 0.866 -2582.2083 -866.3355)">
			<stop offset="0" style="stop-color:#84CFF3"/>
			<stop offset="0" style="stop-color:#A9E0F9"/>
			<stop offset="0.5293" style="stop-color:#668CC1"/>
			<stop offset="1" style="stop-color:#2C559C"/>
		</linearGradient>
		<path style="fill:url(#logo-color-SVGID_9_);" d="M274.26,372.975C385.91,324.82,410.093,184.496,410.093,184.496l0.002,0    c-6.578-63.113-42.272-122.298-101.428-156.451c85.755,49.511,99.365,163.349,42.756,261.399    c-18.961,32.841-43.395,59.746-70.73,79.146c-2.126,1.509-4.27,2.973-6.431,4.39"/>
	</g>
</g></g>
  </defs>
</svg>
