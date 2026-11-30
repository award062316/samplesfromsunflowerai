# 🎈 Birthday Card

A printable **5 × 7 inch** birthday greeting card in one HTML file. It has a front and an inside, a sunflower-gold design, confetti dots and a floating balloon. It uses no JavaScript, no frameworks and no external files.

This sample comes from **Card Studio**, the AI-assisted card generator built by [Sunflower AI Studio](https://sunflowerstudio.net). Card Studio writes the message and picks a style, and the output is a clean, self-contained page like this one.

## Try it

- **View:** open `index.html` in any browser.
- **Print:** press **Ctrl+P** / **⌘P**, set the paper size to **5 × 7 in** (or Letter), turn margins **off** and turn background graphics **on**.
- **Personalize:** edit the text in the `<section class="front">` and `<section class="inside">` blocks, and replace `[Your Name]`.

## Restyle it

All the main colors are CSS variables at the top of the `<style>` block:

```css
:root {
  --ribbon: #f59e0b;   /* sunflower gold */
  --title:  #92400e;
  --card-top: #fefce8;
}
```

Change those values for a new theme. The confetti colors are in `.c1` to `.c5`.

## Built with care

- **Print-ready:** `@page` sets the exact card size, and print styles remove the shadows.
- **Accessible:** semantic sections, ARIA labels, decorative elements hidden from screen readers.
- **Respects motion settings:** the balloon stops floating when the reader has *reduce motion* turned on.
- **Responsive:** scales down to fit on a phone screen.

## About

**Sunflower AI Studio** is a women-owned AI consultancy in Northwest Arkansas. We help businesses use AI in practical, safe ways, from strategy and team training to custom tools like this one. 🌻

[sunflowerstudio.net](https://sunflowerstudio.net)
