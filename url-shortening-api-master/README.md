# Frontend Mentor - URL Shortening API Landing Page

This is my solution to the [URL Shortening API Landing Page challenge on Frontend Mentor](https://www.frontendmentor.io).

## Overview

### The Challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size
- Shorten any valid URL using the TinyURL API
- See a list of their shortened links
- Copy the shortened link to their clipboard with a single click
- Receive an error message when the input field is empty

### Screenshot

c:\Users\USER\Downloads\127.0.0.1_5500_url-shortening-api-master_index.html_.png
---

## My Approach

### Built With

- HTML5 (semantic structure)
- Bootstrap 5 (layout and responsiveness)
- Vanilla JavaScript (API integration and interactions)
- TinyURL API (URL shortening)
- Google Fonts — Poppins

---

### How I Built It

I built this step by step, section by section:

1. **Navbar** — Used Bootstrap's `navbar-expand-lg` for the responsive hamburger menu. Styled the brand, nav links, login link and Sign Up pill button from scratch without relying on Bootstrap's button classes.

2. **Hero Section** — Used Bootstrap's grid (`col-md-6`) to split the text and illustration side by side on desktop. On mobile the image stacks on top using Bootstrap's `order` classes (`order-1 order-md-2`). Used `overflow-x: hidden` on the section to allow the image to bleed off the right edge without causing a horizontal scrollbar.

3. **Shortener Section** — Built a flex form with a text input and submit button sitting on a dark purple card with a background SVG. The card overlaps the hero section using a negative `margin-top`.

4. **API Integration** — Used the TinyURL API via a CORS proxy (`allorigins.win`) since TinyURL blocks direct browser requests. The fetch call is a simple GET request and the response is plain text, not JSON.

5. **Results List** — Each shortened URL appears as a white card below the shortener box showing the original URL, the shortened link, and a Copy button. Results are prepended so the newest always appears at the top.

---

### JavaScript Logic

This was the most challenging part of the project. Key things I handled:

**Input Validation**
```js
if (!url) {
  input.classList.add('is-error');
  errorText.classList.remove('d-none');
  return;
}
```

**API Call with CORS Proxy**
```js
async function shortenUrl(url) {
  const proxyUrl = 'https://api.allorigins.win/get?url=' 
    + encodeURIComponent('https://tinyurl.com/api-create.php?url=' 
    + encodeURIComponent(url));
  const response = await fetch(proxyUrl);
  const data = await response.json();
  return data.contents;
}
```

**Copy to Clipboard**
```js
navigator.clipboard.writeText(shortened);
this.textContent = 'Copied!';
this.classList.add('copied');
setTimeout(() => {
  this.textContent = 'Copy';
  this.classList.remove('copied');
}, 2000);
```

**Loading State** — The button text changes to "Shortening..." and is disabled during the API call to prevent duplicate requests, then resets when done.

---

### Responsive Design

| Breakpoint | Behaviour |
|---|---|
| Mobile (< 768px) | Image on top, text centred below, form stacks vertically |
| Tablet (768px - 991px) | Image sits right, mirrors desktop layout |
| Desktop (> 992px) | Two column layout, image bleeds off right edge |

---

## What I Learned

- How to handle CORS restrictions when consuming third-party APIs directly from the browser
- Using Bootstrap's `order` classes to reorder elements between mobile and desktop without duplicating HTML
- Using `overflow-x: hidden` instead of `overflow: hidden` to prevent horizontal scroll while keeping vertical layout intact
- Using `e.preventDefault()` to handle form submission without a page reload

---

## Author

- Eke Glory Chidera
- GitHub — [@lorydera](https://github.com/Lorydera)