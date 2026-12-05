# React Slider — a carousel component built from scratch

A reusable slider/carousel component written in React and TypeScript without any carousel library, with its own webpack setup.

Built in 2020 by hand (pre-AI tooling).

## Features

- Accepts any React children as slides (text, images, iframes, components)
- Drag/swipe navigation with a threshold, so a short accidental drag snaps back instead of changing the slide
- Smooth CSS `transform` animation between slides
- Optional infinite loop (`infinity`)
- Optional page bar to jump to any slide (`slideX`)
- Responsive: slide width follows the window size through a custom `useWindowSize` hook

## Usage

```tsx
<Slider slideX={true} infinity={true}>
  <div>Slide 1</div>
  <img src="..." alt="Slide 2" />
  <div>Slide 3</div>
</Slider>
```

| Prop       | Type      | Description                                  |
|------------|-----------|----------------------------------------------|
| `children` | ReactNode | The slides                                   |
| `slideX`   | boolean   | Show the page bar to jump to any slide       |
| `infinity` | boolean   | Loop from the last slide back to the first   |

## Tech stack

React 16, TypeScript, custom webpack 4 config (TypeScript, CSS and image loaders, dev server). No UI or carousel libraries.

## Run locally

```bash
npm install
npm start            # webpack dev server
npm run build        # production build
```

## Author

Aleksandr Dombrovski — AI-Native Product Engineer (React, TypeScript, AI), Tallinn, Estonia.
