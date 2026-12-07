---
title: Embed Orb Custom on your website
shortTitle: Embed Orb Custom
metaDescription: Embed the Orb Custom web test in an iframe on your own website, with automatic resizing and correctly placed popups.
section: Deploy & Configure
---

# Embed Orb Custom

You can embed your customized Orb web test on your own website with an `iframe`. Visitors run the test without leaving your site.

---

## Add the iframe

```html
<iframe
  title="Orb web test"
  src="https://yourname.test.orb.net/?hideLocalePicker="
  style="display:block; width:100%; height:100svh; min-height:40rem; border:0;"
></iframe>
```

| Setting | What it does |
| --- | --- |
| `src` | Your customized web test address (replace `yourname`). `hideLocalePicker` hides the web test's own language dropdown picker. Leave it off to show the language selector. |
| `height` | Pick a fixed height. The test scrolls inside the frame. |

By default the web test follows the visitor's browser language. To force one, add `locale` to the address, for example `&locale=fr`. Supported: `en`, `es`, `fr`, `nl`, `ru`. The language must also be one your web test supports.

---

## Optional: size the frame to fit the test

By default the test scrolls inside the frame. To make the frame grow to fit the test, so your page scrolls instead, make two changes to your `iframe` tag: add `scrolling="no"` and add `id="orb-web-test"`. Then add this script after the `iframe`:

<details>
<summary>Show the script</summary>

The test sends your page its height. Your page sends back how much of the frame is visible, so popups appear in view.

```html
<script>
  (function () {
    var frame = document.getElementById('orb-web-test')
    var origin = new URL(frame.src).origin

    function sendViewport() {
      if (!frame.contentWindow) return
      var rect = frame.getBoundingClientRect()
      var top = Math.max(0, -rect.top)
      var bottom = Math.min(rect.height, window.innerHeight - rect.top)
      frame.contentWindow.postMessage(
        { type: 'orb-embed-viewport', top: top, height: Math.max(0, bottom - top) },
        origin
      )
    }

    window.addEventListener('message', function (event) {
      if (event.origin !== origin) return
      if (!event.data || event.data.type !== 'orb-embed-height') return
      var height = Number(event.data.height)
      if (isFinite(height) && height > 0) {
        frame.style.height = Math.ceil(height) + 'px'
        requestAnimationFrame(sendViewport)
      }
    })

    frame.addEventListener('load', sendViewport)
    window.addEventListener('scroll', sendViewport, { passive: true })
    window.addEventListener('resize', sendViewport)
  })()
</script>
```

Messages: `orb-embed-height` (`height` in pixels) from the test to your page, and `orb-embed-viewport` (`top`, `height` in pixels) from your page to the test.

</details>

---

## Things to know

- **Links open in the full window.** Most links inside the test open in your page's top-level window, not inside the frame. A few, such as live share links, open in a new tab.
- **Content Security Policy.** If your site sets one, allow the test in `frame-src`, for example `frame-src https://yourname.test.orb.net`.

