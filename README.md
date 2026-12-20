# HooBank

A responsive fintech landing page inspired by modern digital banking products. Built with React, Vite, and Tailwind CSS, HooBank showcases payment features, account benefits, testimonials, partner logos, and calls to action in a polished dark-themed interface.

## Preview

![HooBank interface](src/assets/robot.png)

## Features

- Responsive navigation for desktop and mobile
- Hero section with a getting-started call to action
- Business statistics and rewards highlights
- Product and card-deal sections
- Customer testimonials
- Partner and client logos
- Social media links and organized footer navigation
- Tailwind CSS styling with custom gradients and animations

## Tech Stack

- React 18
- Vite 8
- Tailwind CSS 3
- PostCSS
- Autoprefixer

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open the local URL printed by Vite in your browser.

### Production Build

```bash
npm run build
```

### Preview the Build

```bash
npm run preview
```

## Project Structure

```text
hoobank/
├── public/
│   └── hoobank.svg
├── src/
│   ├── assets/
│   ├── components/
│   ├── constants/
│   ├── App.jsx
│   ├── index.css
│   ├── main.jsx
│   └── style.js
├── index.html
├── package.json
├── postcss.config.cjs
├── tailwind.config.cjs
└── vite.config.js
```

## Customization

- Update navigation, features, statistics, testimonials, footer links, and client logos in `src/constants/index.js`.
- Replace or add images in `src/assets/`.
- Update global colors and fonts in `tailwind.config.cjs`.
- Modify shared styles and Tailwind class combinations in `src/style.js`.
- Edit page sections in `src/components/`.

## License

This project is provided for educational and demonstration purposes.
